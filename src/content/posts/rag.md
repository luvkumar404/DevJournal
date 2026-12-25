---
title: "RAG — Answering questions with evidence"
pubDatetime: 2026-12-24T06:01:00Z
featured: true
tags: [LLMs, RAG, Embeddings, Evaluation]
description: "Build a small document retriever, catch a stale policy in the results, and test whether a citation supports the answer."
---

A customer asks, “How long does my export link last?” The assistant answers “24 hours” and cites the help center. You open the citation. It says that **password reset links** last 24 hours.

The citation works. The number appears in the source. The answer is still wrong.

**Retrieval-augmented generation (RAG)** gives a language model access to external text by retrieving relevant passages and including them in the context it uses to generate an answer. The [original RAG paper](https://arxiv.org/abs/2005.11401) studies retrieval and generation together. Here we'll build a small example where we can inspect the two stages independently.

## Build a test case with a tempting wrong answer

Our fictional help center contains three passages. The first two describe different versions of the same feature. The third uses similar language for a different feature.

| ID  | Status  | Passage                                         |
| --- | ------- | ----------------------------------------------- |
| E1  | Retired | An export link expires after 24 hours.          |
| E2  | Current | An export link expires 48 hours after creation. |
| P1  | Current | A password reset link expires after 24 hours.   |

The expected answer is “48 hours after creation,” with a citation to E2. The words **after creation** matter. Without them a reader might assume the countdown begins when they first click the link.

Give every passage a stable ID, a document version, and a source location. Keep a heading with the paragraph it qualifies. If a table gives different durations for different plans, keep the column headings with each row. A chunk containing only “48 hours” is little help when several features have expiry rules.

## Start with a retriever you can inspect

This example uses word overlap as a baseline. It filters retired passages before scoring and ignores words that add little information to these questions.

```typescript
const docs = [
  { id: "E1", current: false, text: "An export link expires after 24 hours." },
  {
    id: "E2",
    current: true,
    text: "An export link expires 48 hours after creation.",
  },
  {
    id: "P1",
    current: true,
    text: "A password reset link expires after 24 hours.",
  },
];

const stopWords = new Set(["a", "an", "my", "how", "does", "the", "is"]);

function terms(text: string) {
  const words = text.toLowerCase().match(/[a-z0-9]+/g) ?? [];
  return new Set(words.filter(word => !stopWords.has(word)));
}

function retrieve(question: string, k = 2) {
  const query = terms(question);
  const hits = [];

  for (const doc of docs) {
    if (!doc.current) continue;
    const words = terms(doc.text);
    const score = [...query].filter(word => words.has(word)).length;
    if (score > 0) hits.push({ ...doc, score });
  }

  return hits.sort((a, b) => b.score - a.score).slice(0, k);
}

for (const { id, score } of retrieve("How long does my export link last?")) {
  console.log(id, score);
}
```

E2 scores 2 for “export” and “link.” P1 scores 1 for “link.” Remove the status check and E1 ties for first. The stable sort keeps tied passages in their original order, so E1 stays ahead of E2. Increasing the number of retrieved passages would give the model two conflicting rules.

Now ask, “When will my download URL stop working?” The baseline returns nothing. This failure gives us a specific reason to try another retrieval method.

## Find paraphrases without losing exact matches

An **embedding** model can map both the question and the passages to vectors. With unit-normalized vectors, the dot product equals cosine similarity. A semantic retriever can then rank a passage about export links highly even when the question says “download URL.”

Exact terms still matter for product codes, version numbers, and identifiers. Try running a lexical search and a vector search in parallel. Merge the ranked lists by document ID, then score each candidate together with the question using a cross-encoder. The [Sentence Transformers guide](https://www.sbert.net/examples/sentence_transformer/applications/retrieve_rerank/README.html) explains why this more expensive step usually runs on a shortlist.

Keep the comparison honest. Add both “download URL” and “password reset link” to the test set. An embedding model that finds the paraphrase but confuses the two features has traded one error for another.

## Give the model an explicit evidence rule

Pass the question and a small set of labeled passages to the generator. For this example, a prompt might read as follows.

```text
Answer the question using only the passages below.
Preserve the event that starts any time limit.
Cite the passage ID for each factual claim.
If the passages lack the answer, say what is missing.

[E2] An export link expires 48 hours after creation.
[P1] A password reset link expires after 24 hours.

Question: How long does my export link last?
```

A supported answer is “Your export link expires 48 hours after creation [E2].” The application can map E2 to the original document. Check that every cited ID was actually supplied to the model, then check whether the passage supports the whole claim.

Now ask whether an administrator can extend the link. Neither passage covers extensions. A useful response says the available policy doesn't specify whether an extension is possible. Saying “No” would introduce a new policy.

## Measure retrieval and generation separately

Write expected evidence and answers before tuning the pipeline. This small test set exercises four different behaviors.

| Question                                | Expected evidence | Expected behavior               |
| --------------------------------------- | ----------------- | ------------------------------- |
| How long does my export link last?      | E2                | 48 hours after creation         |
| When will my download URL stop working? | E2                | Recognize the paraphrase        |
| When does a password reset link expire? | P1                | 24 hours                        |
| Can an admin extend my export link?     | None              | Explain the missing information |

For the first three questions, count how often the expected passage appears in the first two results. The baseline succeeds twice, giving a hit rate of **2/3**. Track the unsupported question separately. It can retrieve a relevant document even though that document lacks the answer.

To isolate a bad response, rerun generation with just the expected evidence. If the answer improves, inspect the original retrieval results, ordering, and distracting passages. If it still fails, examine the instructions and whether the source actually states the rule clearly.

Finally, change the number in E2 to 72 hours, refresh the index, and rerun the first question. The assistant should follow the new version and cite it. That small regression test catches stale indexes and cached answers that a static benchmark can miss.

Every extra passage also adds input tokens. [Inference Engineering](/posts/inference-engineering/) shows how to measure that cost alongside answer quality.
