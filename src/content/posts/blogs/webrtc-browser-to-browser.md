---
title: "How Does WebRTC Connect Two Browsers Without a Middleman?"
pubDatetime: 2026-12-25T09:20:00+05:30
tags: [WebRTC, Networking, TypeScript]
description: "Send a message between two tabs, follow SDP and ICE through a NAT, and inspect the selected candidate pair to see whether TURN carried the bytes."
---

You're building a collaborative whiteboard. Your friend draws a spectacularly bad horse. Halfway through the tail you accidentally kill the WebSocket server, yet the tail keeps growing on your screen.

Refresh the page and suddenly you can't connect at all.

That would be a fun bug report. It's also a pretty good demonstration of WebRTC. Two browsers can use a server to find each other, agree on a connection, then send drawing events over a different path. Losing the first path doesn't necessarily interrupt the second.

But hang on. Both laptops are behind routers. Neither browser has a public URL. You didn't open a port. **Where did the first packet go?**

## Two conversations, one horse

WebRTC gives JavaScript an `RTCPeerConnection`. Each browser creates its own instance. There's no `connect("my-friend")` method because the browser has no idea who your friend is, which room they're in, or whether they're allowed to draw on your canvas.

Your app handles that introduction through **signaling**. You can forward messages over a WebSocket, exchange them through HTTP requests, or copy and paste them between machines if you enjoy making demos unnecessarily suspenseful. WebRTC doesn't prescribe that transport.

The caller creates an **offer**. The receiver applies it as a remote description and creates an **answer**. The caller applies the answer. Each side now has a local description of what it's offering or accepting and a remote description of what its peer volunteered.

The bulky string inside each description uses the Session Description Protocol, or **SDP**. Open one in DevTools and search for these fields.

- `m=application` describes the data transport in our example. Add a microphone and you'd also expect an audio section.
- `a=ice-ufrag` and `a=ice-pwd` supply credentials used in connectivity checks.
- `a=fingerprint` identifies the certificate expected during the encrypted handshake.
- `a=candidate` lines can advertise potential network endpoints. More candidates can also travel separately.

There's a good reason to authenticate signaling and authorize room membership. The certificate fingerprint arrives through that channel. If a stranger can substitute their own description, an encrypted connection might deliver your masterpiece to precisely the wrong person. Keep raw descriptions out of public bug reports too.

<figure>
  <img src="/diagrams/webrtc-setup.svg" width="929" height="735" loading="lazy" alt="Tab A sends an SDP offer through signaling to B. B returns an answer. After candidate exchange the peers check paths, establish DTLS and SCTP, and open a data channel." />
  <figcaption><a href="/diagrams/webrtc-setup.excalidraw" download>Download the editable connection sequence</a></figcaption>
</figure>

The drawing squashes a few overlapping activities into a timeline. In particular, connectivity checks can begin while candidates are still arriving. Let's build the slower, easier-to-inspect version first.

## Send one message between two tabs

Put the following blocks together in a TypeScript module loaded by a blank page on localhost. Use two tabs in the same browser profile and origin. We'll borrow [BroadcastChannel](https://developer.mozilla.org/en-US/docs/Web/API/Broadcast_Channel_API) as a tiny signaling service. It reaches tabs in the same storage partition. Your friend's laptop will need a real signaling transport.

```ts
const signal = new BroadcastChannel("horse-demo");
const pc = new RTCPeerConnection();

pc.onconnectionstatechange = () => console.log(pc.connectionState);

function wire(channel: RTCDataChannel) {
  channel.onmessage = event => console.log("received", event.data);
  channel.onopen = () => {
    signal.close();
    channel.send("Please explain the fifth leg.");
    void showPath(pc);
  };
}

pc.ondatachannel = event => wire(event.channel);
```

Closing the signaling channel on purpose is my favorite part of this experiment. Both tabs send a message after closing their own connection to the introductions desk. The only call to `channel.send` belongs to WebRTC.

We'll wait for the browser to finish gathering candidate addresses before sending each description. This lets us forward a single object in each direction. Make sure you send the **current local description** after gathering. The initial offer you got back from `createOffer()` won't magically acquire the later candidates.

```ts
async function publish(description: RTCSessionDescriptionInit) {
  await pc.setLocalDescription(description);

  if (pc.iceGatheringState !== "complete") {
    await new Promise<void>(resolve => {
      function check() {
        if (pc.iceGatheringState !== "complete") return;
        pc.removeEventListener("icegatheringstatechange", check);
        resolve();
      }
      pc.addEventListener("icegatheringstatechange", check);
    });
  }

  signal.postMessage(pc.localDescription!.toJSON());
}

signal.onmessage = async (event: MessageEvent<RTCSessionDescriptionInit>) => {
  await pc.setRemoteDescription(event.data);
  if (event.data.type === "offer") {
    await publish(await pc.createAnswer());
  }
};

async function start() {
  wire(pc.createDataChannel("sketch"));
  await publish(await pc.createOffer());
}

if (location.hash === "#caller") void start();
```

Only the caller creates the channel. Doing it before creating the offer gives the browser a reason to negotiate a data transport. On the receiving side the `datachannel` event delivers the matching channel. Creating another channel with the same label there would give you two independent channels. Labels aren't unique IDs.

Add this last function to peek at the path once the channel opens. Follow the transport's pointer to the selected candidate pair. A list of all the candidates the browser discovered would tell you which paths it considered, and we'd like to know which one won.

```ts
async function showPath(connection: RTCPeerConnection) {
  const stats = await connection.getStats();
  stats.forEach(report => {
    if (report.type !== "transport" || !report.selectedCandidatePairId) return;
    const pair = stats.get(report.selectedCandidatePairId);
    if (!pair) return;
    const local = stats.get(pair.localCandidateId);
    const remote = stats.get(pair.remoteCandidateId);
    console.log("path", local?.candidateType, remote?.candidateType);
  });
}
```

For a quick run, save the module as `demo.ts` in an empty directory with an `index.html` containing `<script type="module" src="/demo.ts"></script>`. Start a local TypeScript dev server such as Vite with `npx vite`. Open its printed URL first, then open the same URL with `#caller` appended in a second tab. Check both consoles. Open the receiver first because BroadcastChannel doesn't store messages for future listeners.

You may see `host host`. No stats line simply means the reports we looked for weren't available at that moment. Inspect the full [WebRTC statistics report](https://www.w3.org/TR/webrtc-stats/) if you're curious. Close both tabs between runs. This little demo assumes exactly two peers, one offer and a friendly environment.

## Why the address on your laptop is a lousy invitation

Suppose my laptop has address `192.168.1.8` at home. You might have a printer at that exact address. Sending your horse there is unlikely to help either of us.

When I send a UDP packet out through my router, network address translation (NAT) can replace my private source address and port with a public address and port. The router keeps state so it can translate eligible replies back to my laptop. A second NAT at my provider might translate it again.

A **STUN** server can tell me what source address and port it observed on a binding request. That gives me a **server-reflexive** candidate, abbreviated `srflx`. I can advertise it alongside a local **host** candidate. Browsers may represent local addresses with mDNS names to limit address disclosure.

So we're done, right? Tell you the public port and start drawing?

Try changing the destination of my next packet from the STUN server to your laptop. Some NATs assign a different mapping for that destination. Some filters accept replies only from endpoints I've already contacted. The fact that the STUN server could reply proves surprisingly little about whether you can.

## ICE runs the experiment

Interactive Connectivity Establishment, or **ICE**, gathers candidates, exchanges them via signaling and forms compatible local and remote pairs. Picture two lists of possible addresses with a line connecting each plausible combination. Each line is a hypothesis.

The ICE agents prioritize the pairs and send authenticated STUN binding checks over potential paths. Outbound checks on both sides can create the NAT state needed for traffic to pass. A check can even reveal a previously unknown mapping, producing a **peer-reflexive** candidate (`prflx`).

One agent takes the controlling role and nominates a working pair. The details of priorities, checklists and nomination live in [RFC 8445](https://www.rfc-editor.org/rfc/rfc8445). It's tempting to think ICE runs a speed test and picks the fastest link. A successful check establishes reachability. Pair priorities and nomination policy matter too.

Our demo specified no STUN or TURN servers. It can exercise the browser APIs on one machine but tells you very little about office firewalls. For a real deployment pass a configuration like this to the constructor. Supply the values from your authenticated backend.

```ts
function connect(stunUrl: string, turn: RTCIceServer, relayOnly = false) {
  return new RTCPeerConnection({
    iceServers: [{ urls: stunUrl }, turn],
    iceTransportPolicy: relayOnly ? "relay" : "all",
  });
}
```

The TURN entry needs a server URL and appropriate credentials. Issue temporary credentials so a copied frontend bundle doesn't hand strangers permanent use of your bandwidth.

## Sometimes the middleman carries the horse

A **TURN** server allocates a relay address on the client's behalf. The client can advertise that address as a `relay` candidate. Its peer sends packets there and the server forwards them over the client's connection to TURN. Either side, or both, can use a relay.

<figure>
  <img src="/diagrams/webrtc-paths.svg" width="930" height="702" loading="lazy" alt="On a direct route encrypted data travels between the peers after STUN discovery. On a relayed route encrypted data travels through a TURN allocation. Signaling is separate in both cases." />
  <figcaption><a href="/diagrams/webrtc-paths.excalidraw" download>Download the editable path comparison</a></figcaption>
</figure>

TURN can gather an allocation while direct candidates are being collected. Waiting for a direct connection to fail before even contacting TURN would add delay. A relay costs bandwidth and can add latency, but a slightly laggy whiteboard beats a spinner. Sometimes you deliberately choose relay-only mode to avoid sharing direct candidate addresses with another participant.

Try setting `relayOnly` on both ends with a working TURN service. Inspect the selected pair again, then disable the relay configuration while leaving relay-only policy on. That negative test is a handy way to catch a demo that's quietly succeeding over local Wi-Fi. [RFC 8656](https://www.rfc-editor.org/rfc/rfc8656) explains allocations, permissions and their lifetimes.

## What actually travels over a DataChannel?

For the usual UDP path, the stack is application messages over SCTP over DTLS over UDP. DTLS protects the traffic between peers even when TURN forwards it. SCTP gives us message boundaries, multiple streams and choices about delivery. [RFC 8831](https://www.rfc-editor.org/rfc/rfc8831) is worth a read if you've only used WebSockets.

I'd keep the default reliable, ordered channel for completed strokes and undo commands. For cursor positions I'd create a second channel before the offer.

```ts
const cursor = pc.createDataChannel("cursor", {
  ordered: false,
  maxRetransmits: 0,
});
```

Give each cursor update a sequence number and ignore late arrivals. A lost position is fine when another one is coming. A lost undo operation can leave two people arguing about how many legs the horse has. In the demo you'd also dispatch incoming channels by label so the greeting only goes to `sketch`.

Watch `bufferedAmount`. A tight loop calling `send()` can queue a mountain of obsolete events. Coalesce cursor updates and resume larger transfers on `bufferedamountlow` after setting a suitable threshold. Multiple channels can still compete for the same connection's capacity.

## What changes when the demo grows up?

Send candidates as they arrive with **trickle ICE** to overlap gathering and checks. Apply remote candidates with `addIceCandidate()`, queueing early ones until the matching remote description is set. Keep candidates associated with the right negotiation, especially across ICE restarts.

Keep signaling available for reconnects and renegotiation. Two users can make offers simultaneously, a collision called glare. [MDN's perfect negotiation pattern](https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API/Perfect_negotiation) describes how polite and impolite peers resolve it. When a laptop switches networks, an ICE restart may need another offer and answer.

That explains our opening bug. The established path could finish drawing the tail. Refreshing destroyed the peer connection, and the only service that knew how to introduce the two browsers was down.

## Key takeaways

- Signaling carries descriptions and candidates. A selected ICE pair carries the application traffic.
- STUN reveals an observed address. ICE checks reachability. TURN supplies a relay when needed or requested.
- Inspect the selected pair on both peers before claiming a connection was direct.
- Choose delivery semantics for each message. Let a stale cursor vanish. Keep the undo.
