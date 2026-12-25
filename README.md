# DevJoural

DevJoural is a collection of AI and backend engineering guides built with Astro and Tailwind CSS. The guides use TypeScript examples and diagrams to trace a customer's question through a language model or an event through a Kafka cluster.

## Read the guides

- [LLM 101](src/content/posts/llm-101.md) follows a prompt through a transformer and shows how temperature changes token selection.
- [Inference Engineering](src/content/posts/inference-engineering.md) breaks down response latency and estimates the memory a conversation needs.
- [Retrieval-augmented generation](src/content/posts/rag.md) builds a small retriever and tests whether a citation supports an answer.
- [Kafka Architecture](src/content/posts/kafka-architecture.md) traces an export event through brokers, replicas, and consumer groups. The [editable diagram](public/diagrams/kafka-architecture.excalidraw) is included.

## Blogs

The [Blogs index](src/pages/blogs/index.astro) lists articles from [src/content/posts/blogs](src/content/posts/blogs). A file named `blogs/example.md` in the posts collection gets the URL `/blogs/example/`. The same collection powers all posts, tags, archives, RSS and search. Reading time is estimated at 220 words per minute.

- [My AI Agent Deleted Production. Who's Responsible?](src/content/posts/blogs/ai-agent-accountability.md)
- [How Does WebRTC Connect Two Browsers Without a Middleman?](src/content/posts/blogs/webrtc-browser-to-browser.md)
- [Your LLM Sounds Smart. But How Do You Prove It?](src/content/posts/blogs/llm-evaluations.md)

To revise a drawing, open its `.excalidraw` file from [public/diagrams](public/diagrams) in Excalidraw. Save the edited scene and export the matching SVG in light mode with embedded fonts. Update the image dimensions and alt text in the article if needed.

## Run locally

Use Node.js 24 and pnpm 11 to match the [Docker Compose setup](compose.yaml). The minimum Node.js version declared in [package.json](package.json) is 22.23.4.

```sh
pnpm install --frozen-lockfile
pnpm dev
```

Open [localhost:4321](http://localhost:4321/). To run the development server with Docker instead, use `docker compose up` from the repository root.

**Local search** uses the Pagefind index from the last production build. Run `pnpm build` once before testing search and again after changing posts. The build copies the index from `dist/pagefind/` to `public/pagefind/` for the development server.

## Write a guide

Add a Markdown or MDX file under [src/content/posts](src/content/posts). For example, save the following as `src/content/posts/consumer-lag.md` to preview it at [localhost:4321/posts/consumer-lag/](http://localhost:4321/posts/consumer-lag/).

```md
---
title: "Measuring Kafka consumer lag"
description: "Estimate how long a consumer group will take to catch up."
pubDatetime: 2026-12-25T09:00:00+05:30
tags: [Kafka, Monitoring]
---

## How long until the backlog clears?

The producer writes 100 events per second. The consumer processes 150.
At that rate, a backlog of 3,000 events clears in 60 seconds.
```

Only `title`, `description`, and `pubDatetime` are required. See the [content schema](src/content.config.ts) for all fields.

- Set `featured: true` to place a post in the homepage's featured section.
- Set `draft: true` to hide a post in both development and production. Remove it to preview the post locally.
- To schedule a post, set a future `pubDatetime` and leave `draft` off. Development shows it immediately. Production checks the **calendar date** in the site's time zone (`Asia/Kolkata` by default) or the post's `timezone` override. Rebuild and deploy on or after that date.
- Set `modDatetime` when revising a guide. The post list uses this date for sorting when present.

Store diagrams in [public/diagrams](public/diagrams) and reference them from Markdown with a path such as `/diagrams/kafka-architecture.png`.

## Customize the site

| To change                                                         | Edit                                                                              |
| ----------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| Site metadata, time zone, pagination, features, and sharing links | [devjoural.config.ts](devjoural.config.ts)                                        |
| Homepage introduction and post sections                           | [src/pages/index.astro](src/pages/index.astro)                                    |
| About page                                                        | [src/content/pages/about.md](src/content/pages/about.md)                          |
| Colors and typography                                             | [theme.css](src/styles/theme.css) and [typography.css](src/styles/typography.css) |
| Astro integrations, Markdown processing, and fonts                | [astro.config.ts](astro.config.ts)                                                |

## Build and deploy

Set `SITE_URL` in the build environment to your public URL. It defaults to `http://localhost:4321/`, which would put local URLs in the RSS feed and sitemap. Replace the example domain below before deploying.

```sh
SITE_URL=https://example.com/ pnpm build
pnpm preview
```

The build runs Astro's checks, generates the static site, and indexes it with Pagefind. Use the URL printed by `pnpm preview` to check the site, then publish the contents of `dist/` to a static host.

For additional checks, run `pnpm lint` for ESLint and `pnpm format:check` for Prettier. Use `pnpm format` to apply formatting.
