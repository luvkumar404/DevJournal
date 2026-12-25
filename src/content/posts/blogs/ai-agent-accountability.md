---
title: "My AI Agent Deleted Production. Who's Responsible?"
pubDatetime: 2026-12-25T09:30:00+05:30
tags: [AI Agents, Security, Reliability]
description: "Follow a cleanup request from prompt to database commit. Design narrow permissions, meaningful approvals, and an audit trail you can actually use."
---

Imagine opening a pull request on Friday afternoon. Your coding agent has fixed a flaky integration test, removed some unused fixtures, and left a cheerful little note.

> Cleaned up the test workspaces too. All tests pass.

Your phone vibrates. A customer wants to know where their workspace went.

In this hypothetical incident, the agent really did run the tests. They really did pass. The customer, unfortunately, named their workspace **Test Kitchen**.

Here's a question I'd love to put on a whiteboard at the incident review. If we replaced the language model with a particularly enthusiastic intern, handed them the same terminal, and gave them the same instructions, **what would have stopped them?**

If the answer is “hopefully they'd ask,” we've found our first engineering problem.

## Rewind to the last boring decision

The ticket said “clean up the test workspaces left behind by CI.” The agent searched the repository, found a maintenance script, ran its preview mode, then invoked it with a confirmation flag. The script connected using the environment's default database credentials. Its definition of a test workspace was a case-insensitive prefix match on the display name.

Every step has a little local logic. The bug is in how those steps compose. A label chosen by a customer became proof of provenance. A default connection became permission to operate in production. A command-line flag meant to suppress an interactive prompt became evidence of human consent.

It's tempting to fix the prefix match, replay the ticket, see green tests and close the issue. Try one more thought experiment. Tomorrow the model decides that workspaces with no recent logins are probably abandoned. Would your fix protect the customer who's on holiday?

This is where autonomy gets interesting. A conventional scheduled job usually executes a plan somebody reviewed in advance. An agent can choose its next tool based on what the previous tool returned. That's useful when the first test failure leads it to an unexpected dependency. It's dangerous when a failed cleanup leads it to hunt for a more powerful way to perform the same operation.

## Who owns which decision?

I'd put the team deploying the agent on the hook for demonstrating that the workflow is safe enough to run. They chose to connect a probabilistic planner to a real system. That gives the incident a clear owner without pretending one person controlled every part of it.

Here's how I'd divide the follow-up work in this particular incident.

| Owner                  | Question they should be able to answer                     |
| ---------------------- | ---------------------------------------------------------- |
| Workflow owner         | Why could a test repair task invoke maintenance tools?     |
| Platform team          | Which identity made the request, and where was it valid?   |
| Workspace service team | What evidence makes a workspace eligible for cleanup?      |
| Human reviewer         | Which exact change did the interface ask you to authorize? |
| On-call lead           | How do we stop retries and restore affected customers?     |

The model provider might have a bug to investigate too. Preserve the model version and a minimal reproduction if a documented behavior failed. But waiting for a better model leaves today's credentials exactly where they were.

Those are engineering responsibilities. Legal liability depends on facts outside this example. Even inside engineering, blaming the developer who typed the ticket would miss the person with the best opportunity to prevent a repeat. The workspace service owner can make customer workspaces ineligible for this operation regardless of who asks.

## Give the agent a smaller vocabulary

Start by listing everything reachable from the agent process. Include the shell, inherited environment variables, mounted configuration, network access and any job runner it can trigger. A wonderfully restrictive cleanup API buys very little if the same process can run arbitrary commands with the service's database identity.

For this ticket I'd provision a disposable test environment. Let the agent run tests, inspect sanitized logs and submit a cleanup proposal for its own CI run. Keep production credentials out of that environment entirely. Use short-lived workload identities scoped to that run. [AWS's IAM guidance](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) explains the rationale for temporary credentials and least privilege.

The tool could take a run ID and return a preview. The server looks up the caller's project and permitted environment from authenticated context. It joins the run to a registry of fixtures created by the provisioning service. A customer editing their display name can't write to that registry.

Here's a small policy function for the server. Assume a validated request and records loaded from trusted storage. This example lets a run retire its own expired fixtures automatically. Shared staging needs a second pair of eyes.

```ts
type Scope = {
  project: string;
  run: string;
  environment: "ci" | "staging";
};

type Workspace = {
  project: string;
  environment: string;
  fixtureRun: string | null;
  expiresAt: number;
  hasCustomerData: boolean;
};

function decide(scope: Scope, rows: Workspace[], now: number) {
  if (rows.length === 0 || rows.length > 10) return "deny";

  for (const row of rows) {
    if (
      row.project !== scope.project ||
      row.environment !== scope.environment ||
      row.fixtureRun !== scope.run ||
      row.hasCustomerData ||
      !Number.isFinite(row.expiresAt) ||
      row.expiresAt > now
    )
      return "deny";
  }

  return scope.environment === "ci" ? "retire" : "review";
}
```

The deliberately uninteresting part is the absence of a name check. Rename Test Kitchen to “CI fixture 123” and the result stays the same. Rename a genuine fixture to “CEO's Very Important Dashboard” and the result also stays the same. That's a lovely pair of unit tests.

Ten is an illustrative batch limit. An agent can call a tool eleven times. Enforce a cumulative budget per run and project in shared storage, with an atomic reservation so concurrent workers can't each spend the last slot. Also enforce the environment boundary in the infrastructure. TypeScript types disappear at runtime.

[OWASP calls this class of problem excessive agency](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/). One useful distinction in that guidance is between which functions a tool exposes, how much authority those functions carry, and how freely the agent can invoke them. You can tighten each independently.

## Make approval mean something

Here's the shared staging path. A denied request ends at the policy check. An unattended request expires. The agent never receives the executor's credentials.

<figure>
  <img src="/diagrams/agent-approval.svg" width="916" height="636" loading="lazy" alt="The agent proposes fixture IDs. A service denies requests outside scope, sends shared staging changes to a human, then rechecks approved versions before retirement. Decisions and outcomes enter the audit log." />
  <figcaption><a href="/diagrams/agent-approval.excalidraw" download>Download the editable Excalidraw flow</a></figcaption>
</figure>

Compare two prompts.

> Allow the agent to continue?

> Retire 3 expired staging workspaces owned by CI run 814? They'll disappear from staging now. You can restore them for 24 hours. View IDs and expiry times.

I'd happily delete the first prompt from the product. What could a reviewer possibly infer from it? The second gives them a chance to recognize that run 814 belongs to a demo happening in five minutes.

Have the service build that preview from its own records. Store an immutable plan containing the operation, tenant, environment, exact IDs, row versions, requester, policy version and expiry. The reviewer's authenticated action approves that plan once. Check that the reviewer is authorized for that project and independent of the requester where separation of duties matters.

Now introduce a race. While the tab sits open, somebody extends a fixture's lease. The reviewer clicks approve. If the executor reruns “find expired fixtures,” it might retire an entirely different workspace that expired in the meantime. Even a list of IDs can go stale if ownership changes.

Inside a transaction, lock the plan and target records, verify the authorization is still valid, compare versions and rerun the policy. Reject the whole batch on a mismatch. Mark the approved records retired, consume the approval and persist the outcome together. Every eligibility change must participate in that concurrency scheme. If customer data lives in another service, a local row lock alone can't guarantee that invariant.

There's a cost to asking people. Interrupt them for every disposable fixture and they'll learn the fastest route to the green button. Reserve their attention for decisions where they have information the system lacks. Keep production outside this tool's reach even if someone clicks yes.

## What did the database actually do?

Here's a debugging puzzle. The agent transcript says “operation failed.” The audit screen shows an approval. Three fixtures are gone. Which source is lying?

Possibly none. The database committed, the network dropped the response, and the caller observed a timeout. The agent has a reasonable incentive to retry. Give the operation a stable ID and make retries retrieve the recorded result. A fresh ID on every attempt defeats the point.

I'd want to reconstruct a timeline like this illustrative excerpt from structured events.

```json
[
  { "plan": "p42", "event": "proposed", "run": "814", "count": 3 },
  { "plan": "p42", "event": "approved", "actor": "reviewer-7" },
  { "plan": "p42", "event": "committed", "changed": 3, "operation": "op9" },
  { "plan": "p42", "event": "replayed", "operation": "op9" }
]
```

In the real records include timestamps, authenticated principals, target references, decision reasons, model and tool versions, and a trace ID. Record rejected attempts too. A burst of denials followed by a successful request through another tool is worth investigating.

For committed changes, write an outbox record in the same transaction. A separate worker delivers it to a restricted audit store and retries on failure. Consumers deduplicate by event ID. Monitor delivery lag. An empty dashboard during an outbox outage tells you remarkably little.

Resist the urge to dump every prompt and response into that store. Logs can become a second, less protected copy of customer data. The [OWASP Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html) is useful when deciding what to redact and how to protect access. An incident responder needs the authority chain and observed effects more than an eloquent paragraph about what the agent intended.

## Rehearse the ugly bit

Go back to Friday's page. First stop the workflow, revoke its access and pause queued retries. Confirm that already running workers have actually stopped. Preserve the evidence and identify affected records from committed changes. Put someone in charge of customer communication while recovery work proceeds.

For a reversible retirement, check dependencies before restoring visibility. Did a downstream worker start deleting attachments? Did another workspace claim the old name? For a physical deletion, practice restoring a backup into an isolated environment and reconciling the missing records with subsequent writes. Rolling the whole database back could erase everyone else's afternoon.

Then run a small exercise in staging. Seed a customer-owned Test Kitchen beside an expired fixture. Approve a plan, renew the fixture before execution, and simulate losing the response on a separate successful run. Check that the customer survives, the stale approval fails, and the retry produces one retirement. Those are assertions you can keep in CI.

I like the approach in [Google SRE's postmortem chapter](https://sre.google/sre-book/postmortem-culture/). Reconstruct why the decisions made sense at the time and give corrective actions owners. “Remind everyone to be careful” is hard to verify. “The test runner cannot authenticate to production” is something you can test on Monday.

## Key takeaways

- The team deploying the workflow owns its operating boundaries. Assign each missing control to someone who can change it.
- Give the agent freedom to investigate and a narrow set of actions to execute. Derive eligibility from trusted records.
- Bind approval to an expiring, specific plan. Recheck it when the write happens.
- Record committed effects separately from the agent's story. Test recovery with stale approvals and lost responses.

My favorite acceptance test for the fix is still the intern question. Hand someone the same task, the same tools and a very bad idea. Test Kitchen should be fine.
