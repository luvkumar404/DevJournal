---
title: "Inference Engineering — Where the seconds go"
pubDatetime: 2026-12-24T06:02:00Z
featured: true
tags: [LLMs, Inference, KV Cache, Latency]
description: "Break down a slow response, calculate how much GPU memory a conversation needs, and decide when batching helps."
---

A support assistant takes four seconds to explain when an export link expires. You try a faster model and the first word still takes two seconds to appear. Where did those two seconds go?

Start by recording events along the path of one request. A single duration hides the difference between waiting for an available GPU, reading the prompt, and generating the answer.

## Trace the first token

Here is an illustrative trace for one streaming request. Times are elapsed milliseconds on a common clock. For simplicity, assume the client receives one token per event and there is no buffering.

| Event                                        | Elapsed time |
| -------------------------------------------- | -----------: |
| Client sends the question                    |         0 ms |
| Application finishes fetching policy text    |       180 ms |
| Model server starts processing the prompt    |       780 ms |
| Client receives the first token              |     1,080 ms |
| Client receives token 81 and the answer ends |     3,080 ms |

The user experiences **time to first token** (TTFT) of 1,080 ms. The 600 ms gap between fetching the policy and starting prompt processing is worth investigating first. It could include network time, prompt assembly, or queueing. Add timestamps at server arrival and scheduler admission to isolate the queue.

After the first token, there are **80 gaps** between 81 tokens. The average time per output token after the first is 2,000 / 80 = 25 ms. That's 40 tokens per second for this stream during that interval.

```typescript
function streamMetrics(sentMs: number, arrivalsMs: number[]) {
  if (arrivalsMs.length === 0) throw new Error("No tokens received");

  const first = arrivalsMs[0];
  const last = arrivalsMs[arrivalsMs.length - 1];
  const gaps = arrivalsMs.slice(1).map((time, i) => time - arrivalsMs[i]);

  return {
    ttftMs: first - sentMs,
    meanGapMs: gaps.length ? (last - first) / gaps.length : null,
    maxGapMs: gaps.length ? Math.max(...gaps) : null,
    totalMs: last - sentMs,
  };
}

const arrivals = Array.from({ length: 81 }, (_, i) => 1080 + 25 * i);
console.log(streamMetrics(0, arrivals));
```

Try adding 500 ms to the arrival time of every token from index 40 onward. The mean gap rises to 31.25 ms, but the largest gap becomes 525 ms. A reader notices that pause. If your client receives chunks containing several tokens, measure chunk stalls at the client and use server token counts for token rates.

## Separate prefill from decode

A typical decoder-only model server splits inference into two phases.

**Prefill** processes the input tokens together and produces scores for the first output token. The input includes system instructions, chat history, retrieved passages, and the user's question. A ten-word question can arrive with several thousand tokens of supporting text.

**Decode** feeds the selected token back into the model to predict the next one. Each active sequence advances one token per step in ordinary autoregressive decoding. The server can process steps from different sequences together.

This difference gives you a simple experiment. Hold the output length fixed and increase the input length. Then keep the input fixed and increase the output length. Record TTFT and the time between tokens for both runs. Long prompts can affect both metrics because decode still reads information from earlier positions.

## Budget the key-value cache

In [LLM 101](/posts/llm-101/), each attention head uses keys and values for earlier positions. The server can store those tensors and reuse them on the next step. This **KV cache** trades memory for less repeated computation. The [Hugging Face cache guide](https://huggingface.co/docs/transformers/en/cache_explanation) walks through how it grows.

For a model with full attention and the same head layout in every layer, use this estimate for one sequence.

```text
bytes per token =
    2 × layers × KV heads × head dimension × bytes per element
```

The factor of two counts keys and values. Use the number of key-value heads, which can be smaller than the number of query heads in grouped-query attention.

Suppose the model has 32 layers, 8 KV heads, a head dimension of 128, and two-byte cache elements.

- Each token takes `2 × 32 × 8 × 128 × 2 = 131,072` bytes, or 128 KiB.
- A sequence of 4,096 cached tokens takes 512 MiB.
- Sixteen independent sequences of that length take 8 GiB.

This estimate covers the cached tensors alone. Leave room for model weights, temporary buffers, and allocation overhead. Shared prefixes, sliding windows, and cache quantization can change the actual footprint. The [PagedAttention paper](https://arxiv.org/abs/2309.06180) describes how allocating cache in blocks helps a server manage sequences of different lengths.

## Decide when batching helps

Consider three requests that need 10, 50, and 200 output tokens. A fixed batch that admits new work only when the whole batch completes keeps two slots occupied long after the short answers finish. Continuous batching lets the scheduler admit waiting requests as slots open.

The trade-off appears under load. More active sequences can improve total tokens per second while making each decode step take longer. A large incoming prefill can also interrupt streams. If the server supports chunked prefill, try splitting long prompts into smaller units and measure the effect on existing streams.

## Run a comparison you can trust

Replay a fixed mix of short questions, long histories, and document-heavy requests. Warm up the model, then test at several arrival rates. Keep the model, decoding settings, and request mix constant while changing one setting at a time.

| Symptom                                  | First experiment                                            |
| ---------------------------------------- | ----------------------------------------------------------- |
| Queue time rises sharply at peak load    | Compare admission limits at the same request rate           |
| Long prompts delay the first token       | Trim duplicate passages and check answer accuracy           |
| Active streams pause during new requests | Compare prefill chunk sizes                                 |
| Memory runs out as conversations grow    | Log cached tokens per request and check the memory estimate |

Report the median and 95th percentile for first-token latency and stream gaps, alongside completed requests per second and failures. A server that drops the slowest requests can look excellent on latency alone.

For the export assistant, cutting 1,000 unnecessary prompt tokens saves about 125 MiB of cache per active sequence in our example. Before removing text, check whether it contains the rule the customer needs. [The RAG guide](/posts/rag/) gives you a way to run that check.
