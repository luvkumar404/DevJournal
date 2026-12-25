---
title: About DevJoural
description: Practical guides to AI and distributed systems for developers.
---

DevJoural is a collection of AI and backend engineering guides for developers. Each guide takes a question you might face while building an application and works through it with small examples you can check yourself.

## One question, three guides

Imagine a customer asks your support assistant how long an export link lasts. It replies “24 hours.” What would it take to trust that answer?

1. [LLM 101](/posts/llm-101/) follows the prompt through a transformer and shows how a model chooses the next token.
2. [Inference Engineering](/posts/inference-engineering/) measures the wait for the first token and the cost of keeping a conversation in memory.
3. [RAG](/posts/rag/) connects the assistant to product documentation and tests whether its answer matches the evidence.

## Behind the export service

How does the customer get the link in the first place? [Kafka Architecture](/posts/kafka-architecture/) follows an export event from the service that creates the file to the workers that send the email and record the audit entry.

The product policies and timing examples are illustrative. The TypeScript examples use only built-in functions. Paste each one into the [TypeScript Playground](https://www.typescriptlang.org/play) and select **Run** to see the output.

Browse [all posts](/posts/), explore [tags](/tags/), or subscribe to the [RSS feed](/rss.xml).
