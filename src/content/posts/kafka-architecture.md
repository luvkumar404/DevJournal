---
title: "Kafka Architecture — How an event travels through a cluster"
pubDatetime: 2026-12-24T12:55:00Z
featured: true
tags: [Kafka, Distributed Systems, Event Streaming]
description: "Follow an export event through Kafka brokers, replicas, and consumer groups. See what happens when a broker fails or a worker crashes before committing its offset."
---

A customer requests a data export. The file is ready, the email has arrived, and the audit dashboard still shows nothing. A minute later the audit entry appears. Then the customer gets a second email.

How can one event arrive late in one service and twice in another?

We'll follow a single record through Apache Kafka. Along the way, keep three questions separate. **Where is the record stored? Which copies are safe to read? How far has each application processed the log?** Kafka tracks each answer independently.

## Read the architecture diagram

The export service publishes one record to the `export.ready` topic. The topic has three partitions, P0 through P2. The diagram follows P1, where the new record gets offset 42. The yellow boxes are three copies of that same record.

![The export service writes to broker 2, which leads partition P1. Brokers 1 and 3 replicate offset 42. The email group has committed 43 while the audit group has committed 42.](/diagrams/kafka-architecture.png)

<a href="/diagrams/kafka-architecture.excalidraw" download>Download the editable diagram</a> and open it in [Excalidraw](https://excalidraw.com/). Select the image above to zoom in.

Read the solid arrows as the direction the **data** travels. Followers and consumers initiate fetch requests. The arrows show the records they receive in reply. The dashed arrow shows cluster metadata, which tells brokers who leads each partition.

## From an export ID to a partition

A **producer** is the client that writes records. Here the producer runs inside the export service. After the file becomes available, the service creates an event with a key and a value.

```json
{
  "key": "exp-42",
  "value": {
    "eventId": "evt-901",
    "exportId": "exp-42",
    "fileId": "file-815",
    "readyAt": "2026-12-24T09:00:00Z"
  }
}
```

The key identifies the export. The event ID identifies this particular occurrence. If the service republishes the same logical event after a timeout, reusing `evt-901` gives downstream applications a way to recognize it.

A **topic** names a stream of related records. Kafka splits that stream into **partitions**, each an ordered log. With a typical keyed partitioner, the producer hashes the serialized key to choose a partition. Assume `exp-42` maps to P1. The digits in the key happen to match the offset in this example. The broker assigns the offset independently when it appends the record.

Suppose the service later emits a correction for this export. With the same key bytes, partitioner, and partition count, it goes to P1 too. A consumer can read the original and correction in append order. A record at offset 41 in P0 could have arrived before or after either one. Offsets are local to a partition.

Two design consequences follow.

- A busy key can overload a single partition. Adding more consumers cannot split that partition among members of a conventional consumer group.
- Increasing the partition count can change which partition a key hashes to. Existing records stay where they were. Plan the transition if an application depends on per-key order.

## Brokers store records and controllers manage metadata

A **broker** is a Kafka server that stores partition replicas and serves client requests. We have three brokers and a replication factor of three. One possible placement looks like this.

| Partition | Broker 1 | Broker 2 | Broker 3 |
| --------- | -------- | -------- | -------- |
| P0        | Leader   | Follower | Follower |
| P1        | Follower | Leader   | Follower |
| P2        | Follower | Follower | Leader   |

There are nine replicas but only three independent logs. Broker 2 accepts writes for P1 while following P0 and P2. Leadership belongs to a partition, so all three brokers can handle writes at the same time.

The producer starts with a list of **bootstrap servers**. It contacts an available broker to discover the cluster and retrieve topic metadata. Once it learns that broker 2 leads P1, it sends the batch there directly. The bootstrap broker doesn't need to forward each record.

### Where KRaft fits

In a modern Kafka cluster, a **KRaft controller quorum** maintains a replicated log of cluster metadata, including broker registrations, partition assignments, and leadership changes. One controller is active. In our three-voter example, a majority of two can commit metadata changes.

That distinction matters during a failure. Controllers coordinate who should lead P1. Brokers store the actual export records. The producer sends `evt-901` directly to the partition leader, so the event payload never takes a trip through the controller quorum.

See Kafka's [KRaft operations guide](https://kafka.apache.org/41/operations/kraft/) for controller roles and quorum configuration.

## When can the producer report success?

Broker 2 appends the event to P1 at offset 42. Brokers 1 and 3 fetch the new data from broker 2 and append it to their local replicas. Kafka tracks the **in-sync replicas** (ISR), which include the leader and followers that meet its synchronization requirements.

For this example, configure the producer with `acks=all` and the topic with `min.insync.replicas=2`. Those settings answer different questions. The first says which replicas must acknowledge the write. The second sets the minimum size of the in-sync set for that write to succeed.

| Current P1 ISR  | Result for a new write                              |
| --------------- | --------------------------------------------------- |
| Brokers 1, 2, 3 | Wait for all three in-sync replicas.                |
| Brokers 1, 2    | The write can succeed once both have it.            |
| Broker 2 alone  | Kafka rejects the write because the minimum is two. |

The subtle case is the first row. A minimum of two doesn't let the leader ignore a third replica while it remains in sync. A slow follower can therefore increase write latency before Kafka removes it from the ISR.

The leader tracks a **high watermark** that marks the upper boundary of replicated data available to ordinary consumers. Once offset 42 is committed and the watermark reaches 43, a consumer can fetch record 42 in this non-transactional example. Whether anyone has sent an email is a separate question.

Kafka documents these settings in [producer acknowledgements](https://kafka.apache.org/41/configuration/producer-configs/#producerconfigs_acks) and [minimum in-sync replicas](https://kafka.apache.org/41/configuration/topic-configs/#topicconfigs_min.insync.replicas).

### What if broker 2 fails?

Assume all three replicas had offset 42 before the failure. The active controller can elect an eligible replacement, say broker 1. Clients may see a transient error while they refresh their metadata and retry against the new leader. Broker 3 continues to follow P1, now fetching from broker 1.

With two replicas still in sync, writes can resume under our policy. If another replica falls out of sync, the same policy blocks new writes. When broker 2 returns, it catches up before rejoining the ISR.

A timeout can also happen after a record has been stored but before the producer receives its acknowledgement. An idempotent producer helps Kafka recognize retries of the same batch. An application that creates a fresh send for the same business event still needs a stable event ID.

## Why the two groups can disagree

A **consumer group** lets workers share the partitions of a topic. In our email group, worker A reads P1 and worker B reads P0 and P2. The audit group has only worker C, which handles all three partitions. Both groups get to read `evt-901`.

A group coordinator on a broker manages membership and offset commits. When a worker joins or leaves, the group may redistribute partitions in a **rebalance**. A replacement worker resumes from the group's committed position for each partition it takes over.

The committed offset is the **next position to read**. After processing offset 42, the email worker commits 43. Kafka stores these checkpoints in the internal `__consumer_offsets` topic.

| Group | Committed P1 offset | What happens on restart                               |
| ----- | ------------------: | ----------------------------------------------------- |
| Email |                  43 | Resume after the export event.                        |
| Audit |                  42 | Fetch the export event again if it is still retained. |

A worker may already have fetched records beyond its checkpoint. The table tells us where recovery begins. It cannot tell us whether a particular external action finished.

### Estimate how long it takes to catch up

Suppose P1's log end offset advances to 1,043 while the audit checkpoint is still 42. The difference is 1,001 offsets. For a simple log with consecutive records and no transactions or compaction, that's roughly 1,001 records behind.

If the worker processes 150 records per second and producers add 100 per second, the backlog shrinks by 50 per second. Catching up takes about 20 seconds. At 90 records per second, the backlog grows even though the worker is busy. Check lag **per partition** before adding workers. One overloaded partition can dominate the whole group.

## Reproduce a duplicate delivery in TypeScript

Imagine worker A records a request to send an email and crashes before committing 43. Its replacement starts at 42 and sees the event again. Committing first creates the opposite risk. A crash between the commit and the email request can skip the notification.

Run this example to see how a stable event ID lets a notification service collapse two delivery attempts into one queued job. The map represents a shared job store that survives the worker restart in our simulation.

```typescript
type ExportEvent = { eventId: string; fileId: string };

const jobs = new Map<string, string>();
const eventData = { eventId: "evt-901", fileId: "file-815" };
let committedOffset = 42;

function handle(offset: number, event: ExportEvent, crash: boolean) {
  const jobId = "email:" + event.eventId;
  if (!jobs.has(jobId)) {
    jobs.set(jobId, event.fileId);
  }

  if (crash) return;
  committedOffset = offset + 1;
}

handle(committedOffset, eventData, true);
console.log(jobs.size, committedOffset); // 1 42

handle(committedOffset, eventData, false);
console.log(jobs.size, committedOffset); // 1 43
```

In production, a process-local map disappears on restart. Use a durable store with a unique constraint on the job ID and an atomic insert that ignores duplicates. Commit the Kafka offset after the job is durable. If processing several records concurrently, advance the checkpoint only past a continuous run of completed work.

The example guarantees one queued job within the simulation. The sender can still crash after the email provider accepts a request. Reuse the job ID as the provider's idempotency key where supported. Kafka transactions can coordinate consumed offsets with output records written back to Kafka, but an external email provider has its own delivery guarantees.

## Retention makes replay possible

Reading a record leaves it in the log. With a deletion policy, Kafka removes old log segments according to time or size limits. A new analytics group can read retained history without disturbing the email or audit checkpoints. A group that falls behind the earliest retained offset can no longer recover the missing data from that partition alone.

For our export service, replaying audit events may be useful. Replaying notifications to real customers could be costly. Give a backfill its own consumer group and send its output to a test destination until you've checked the results.

Return to the opening incident. For the late audit entry, look at P1's lag, assignment history, and processing rate. For the duplicate email, compare the event ID, partition, and offset across both attempts. The same offset points to a replay. The same event ID at different offsets suggests the event was published more than once. Those observations lead to different fixes.

For a deeper look, Kafka's [design documentation](https://kafka.apache.org/41/design/design/) covers replication and delivery semantics. The [consumer API guide](https://kafka.apache.org/41/javadoc/org/apache/kafka/clients/consumer/KafkaConsumer.html) explains how fetch positions and committed offsets differ.
