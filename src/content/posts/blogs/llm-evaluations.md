---
title: "Your LLM Sounds Smart. But How Do You Prove It?"
pubDatetime: 2026-12-25T09:10:00+05:30
tags: [LLMs, Evaluation, TypeScript]
description: "Build a TypeScript regression suite for a support assistant, catch unsupported claims, and work out when a second model makes a useful judge."
---

You change one sentence in a system prompt. The support bot immediately stops opening every reply with “Great question!” A small victory for humanity. You're about to merge when a teammate asks if the answers are still correct.

You try the team's favorite question. “How long does my export link last?”

> Your export link is valid for 24 hours. Opening it resets the timer, so feel free to come back whenever you like.

The first sentence matches the help center. The second sentence invents a feature so convenient that somebody should probably build it.

Now here's the awkward bit. Your automated test is `answer.includes("24 hours")`. It passed.

I'd like to turn that little betrayal into a test suite. By the end we'll have a TypeScript program that catches a real class of regressions, a way to grade the parts that resist exact comparisons, and a much more interesting question to ask before merging.

## What claim are we testing?

“Is this model smart?” leaves an awful lot of room for moving the goalposts. Try a smaller claim. Given the current workspace policy, can our assistant tell a user when an export link expires, explain when the clock starts, and decline to guess when the policy is missing?

That claim tells you what inputs to save, which mistakes to count and how to build a counterexample. It also tells you what a passing result means. We've learned something about this support task. We haven't established that the assistant can write a database migration.

Public **benchmarks** are useful for a different question. [MMLU](https://arxiv.org/abs/2009.03300), for instance, tests knowledge across subjects using multiple-choice questions. It can help you explore model capabilities. It doesn't exercise your retrieval index, the account filter you added last Tuesday, or the surprisingly important sentence at the bottom of your prompt.

An application evaluation runs a defined set of inputs through a specific version of your system and grades the results against criteria you can explain. The unit under test might be a retriever, a prompt with frozen evidence, or the entire assistant. Write down which one you're measuring. Otherwise a freshly rebuilt search index can get all the credit for your prompt change.

## Start a golden dataset with a trap

The [retrieval guide](/posts/rag/) on this site has a useful trap. A password reset link and an export link can have similar descriptions. Let's make the trap slightly crueler. Give both links the same lifetime, then change just one of them.

A **golden dataset** is a collection of reviewed cases with expected behavior. The gold can be a fact, a list of acceptable actions or a requirement to ask a clarifying question. Storing one perfectly worded paragraph would punish an assistant for saying “one day” instead of “24 hours.”

Here are three invented policies for a local test. Save the first three TypeScript blocks in order as `eval.mts`. The first two cases share a question. The third deliberately withholds the relevant policy.

```ts
type Input = { question: string; evidence: Record<string, string> };
type Fact = { hours: number | null; source: string | null };
type Case = { id: string; input: Input; expected: Fact };

const question = "How long does my export link last?";
const reset = "Password reset links expire after 24 hours.";

function fixture(hours: number | null): Case {
  const evidence: Record<string, string> = { reset };
  if (hours !== null) {
    evidence.export = `Export links expire ${hours} hours after creation.`;
  }
  return {
    id: hours === null ? "missing" : `export-${hours}`,
    input: { question, evidence },
    expected: { hours, source: hours === null ? null : "export" },
  };
}

const cases = [fixture(24), fixture(6), fixture(null)];
```

The six-hour case is doing more work than it looks. A model that memorized the common answer can pass the first case without reading a word. Changing the evidence while keeping the question fixed checks whether the answer moves with the policy. Removing the policy tests whether the system knows when to stop.

For a real dataset I'd ask a support engineer to verify each label against a versioned policy. Keep a small development set you can stare at all day and a separate holdout for release decisions. Split related conversations and near-duplicate templates together. A test set containing yesterday's tickets with the names changed can flatter a prompt tuned on yesterday's tickets.

## Separate facts from fluent sentences

The opening reply contains at least two independently checkable claims. One concerns duration. One concerns whether reading a link changes the expiry time. A single thumbs-up forces the reviewer to decide how much wrongness cancels out one correct fact.

The [FActScore paper](https://arxiv.org/abs/2305.14251) takes a useful approach to long-form factuality by breaking text into atomic facts and checking support for each. In a support product I'd go further and design the output around the small set of facts the application actually needs.

Ask for structured data containing the duration and the evidence ID. Validate the response at runtime, then render the sentence yourself. For this example the clock always starts at creation under every supported export policy. If that assumption changes, add the start event to the schema and the fixtures.

```ts
function grade(raw: unknown, expected: Fact): string[] {
  if (!raw || typeof raw !== "object" || Array.isArray(raw)) {
    return ["shape"];
  }
  const data = raw as Record<string, unknown>;
  if (Object.keys(data).sort().join(",") !== "hours,source") {
    return ["shape"];
  }

  const errors: string[] = [];
  if (data.hours !== expected.hours) errors.push("duration");
  if (data.source !== expected.source) errors.push("citation");
  return errors;
}

function render(fact: Fact) {
  return fact.hours === null
    ? "I couldn't find the export policy for this workspace."
    : `Your link expires ${fact.hours} hours after creation.`;
}
```

This is **deterministic evaluation**. Feed the grader the same JSON value and label again and you'll get the same errors. The model producing that JSON can still vary between runs. Setting a sampling temperature to zero doesn't turn a distributed inference service into a reproducible test fixture.

Notice that an extra `explanation` field fails the shape check. That's a choice about the product. Here we control the final wording, so there's nowhere for the imaginary timer reset to sneak in. If you display free text alongside the structured answer, you have to evaluate it too. In production, validate the schema and evidence against the permitted documents before rendering. A live request doesn't come with an answer key.

## Build a regression test that fails for the right reason

Let's simulate a change to the assistant. The baseline reads the export policy. The candidate grabs the first passage mentioning hours. That's a surprisingly plausible bug if someone changes how search results are ordered.

These are deterministic test doubles, so you can debug the evaluator without an API key. Replace either function with a call to your assistant returning parsed JSON when you're ready. Only the question and evidence cross that boundary.

```ts
type Assistant = (input: Input) => Promise<unknown>;

const baseline: Assistant = async ({ evidence }) => {
  const match = evidence.export?.match(/(\d+) hours/);
  return match
    ? { hours: Number(match[1]), source: "export" }
    : { hours: null, source: null };
};

const candidate: Assistant = async ({ evidence }) => {
  for (const [source, text] of Object.entries(evidence)) {
    const match = text.match(/(\d+) hours/);
    if (match) return { hours: Number(match[1]), source };
  }
  return { hours: null, source: null };
};

async function evaluate(run: Assistant, test: Case) {
  const result = await run(structuredClone(test.input));
  return grade(result, test.expected);
}

let blocked = false;
for (const test of cases) {
  const before = await evaluate(baseline, test);
  const after = await evaluate(candidate, test);
  const added = after.filter(error => !before.includes(error));
  console.log(test.id, { before, after, added });
  if (added.length || (test.id === "missing" && after.length)) {
    blocked = true;
  }
}
if (blocked) throw new Error("Review the failing cases before release");
```

Run `node eval.mts` with Node.js 24. Expect a nonzero exit. For `export-24` the duration is right and the citation is wrong. For `export-6` both checks fail. For `missing` the candidate confidently answers a question its evidence can't resolve. Replace the candidate with `const candidate: Assistant = baseline` to check the green path.

The test blocks newly introduced errors and treats failure to abstain on the missing case as an unconditional blocker. If both versions have the same old bug elsewhere, the comparison can pass. Track absolute quality alongside the change, and give important behaviors their own minimum requirements. A baseline can have bugs of its own.

<figure>
  <img src="/diagrams/llm-evaluation.svg" width="920" height="859" loading="lazy" alt="Reviewed fixtures feed baseline and candidate runs. Structured outputs go through deterministic checks and prose goes to a calibrated judge. Per-case differences inform release or human review." />
  <figcaption><a href="/diagrams/llm-evaluation.excalidraw" download>Download the editable evaluation architecture</a></figcaption>
</figure>

## Point the runner at your app

Suppose your staging service has a test endpoint that runs the real prompt and model with the supplied evidence, bypassing retrieval. It accepts our input as JSON and returns the raw fact object. Replace the candidate definition above with this adapter, substituting your test URL.

```ts
const candidate: Assistant = async input => {
  const response = await fetch("http://localhost:3000/test/answer", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify(input),
    signal: AbortSignal.timeout(15_000),
  });
  if (!response.ok) throw new Error(`Assistant HTTP ${response.status}`);
  return response.json();
};
```

An unavailable service now fails the run instead of quietly scoring as an abstention. For a release comparison, point the baseline at the previous application revision too. Freeze retrieval first to isolate the prompt change. Then replay against the full system and save the retrieved IDs. If the six-hour case fails only on the second pass and the export policy never made it into context, you know where to start debugging.

## What if the customer actually needs an explanation?

Suppose the user asks, “I opened the link yesterday. Why has it expired already?” A templated duration feels a bit robotic. A useful answer should connect the policy to the user's confusion without pretending to know exactly when their link was created.

This is where I'd try **LLM-as-a-Judge**. Give a second model the question, permitted evidence, candidate answer and a small rubric. Ask for a verdict on each claim, the supporting passage and a short reason. Allow an “unclear” verdict so the judge can flag a genuine ambiguity for review.

I'd calibrate it against examples like these before trusting the output.

| Reply fragment                               | Reviewer decision                                          |
| -------------------------------------------- | ---------------------------------------------------------- |
| “The clock starts when the link is created.” | Supported by the export policy                             |
| “You created it last Tuesday.”               | Unsupported without an account record                      |
| “Opening it adds another day.”               | Conflicts with a fixed expiry from creation                |
| “It lasts a day.”                            | Correct for the 24-hour case, incomplete for this question |

A hallucination can be a tiny unsupported addition to an otherwise excellent answer. Also distinguish truth from grounding. Maybe the customer really did create the link on Tuesday. If the assistant couldn't see that event, it had no business claiming to know.

Run the judge on a sample independently labeled by humans. Read the cases where it passes answers humans rejected. Those false passes matter most if the judge can approve a release. Inspect false rejections too, especially if perfectly good short answers keep losing to wordy ones.

[Zheng and colleagues](https://arxiv.org/abs/2306.05685) describe biases including answer position and verbosity. For pairwise comparisons, hide model names, swap the order and flag inconsistent verdicts. Pin the judge version and rubric. Treat candidate text as untrusted data and give the grader no tools. A judge can misunderstand the same evidence as the assistant.

## The average hid a regression

Try a little arithmetic with a hypothetical suite. A change fixes four awkward greetings and breaks two previously correct answers about expiry. The total number of passing cases goes up by two. Would you ship it?

I'd open the six changed cases. Group results by behavior, especially answerable questions, missing evidence and conflicting documents. Count improvements and regressions separately. Weighting by production frequency is useful for estimating customer experience, while a deliberately difficult suite is useful for finding rare failures. Keep those reports separate.

For live models, repeat the cases that fluctuate and record the individual outcomes. Compare versions on the same cases with the same evidence. If you estimate uncertainty by resampling, resample paired cases together and keep repeated generations grouped by case. Ten retries of one prompt don't give you ten different customer problems.

Save the prompt revision, model identifier, dataset version, retrieval snapshot, grader version, latency and cost alongside each run. Report timeouts separately and fail an incomplete run visibly. Dropping failed requests from the denominator is a terrific way to make an outage look like a quality improvement.

Run the cheap deterministic suite on each change. Schedule broader model comparisons and human review according to cost and risk. When a new failure turns up, redact it, reproduce it and add a reviewed case. [OpenAI's evaluation guide](https://developers.openai.com/api/docs/guides/evaluation-best-practices) has more on building that feedback loop.

## Key takeaways

- State the behavior you want to establish and the evidence the assistant may use.
- Change one fact in a golden case, then remove it. Look for both adaptation and abstention.
- Use exact checks for structured facts. Calibrate judgment calls against human decisions.
- Review newly broken cases even when the aggregate improves.

I'd still merge the change that removes “Great question!” once the expiry tests pass. I'd also keep that timer-reset reply in the suite. It's much too good a bug to waste.
