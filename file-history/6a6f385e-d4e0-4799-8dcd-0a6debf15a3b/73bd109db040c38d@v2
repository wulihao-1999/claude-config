---
title: "LLM Wiki Pattern"
source: "https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f"
description: "Andrej Karpathy 提出的 LLM Wiki 模式——用 LLM 构建和维护个人知识库"
---

## LLM Wiki

A pattern for building personal knowledge bases using LLMs.

## The core idea

Most people's experience with LLMs and documents looks like RAG: you upload a collection of files, the LLM retrieves relevant chunks at query time, and generates an answer. This works, but the LLM is rediscovering knowledge from scratch on every question. There's no accumulation. Ask a subtle question that requires synthesizing five documents, and the LLM has to find and piece together the relevant fragments every time. Nothing is built up.

The idea here is different. Instead of just retrieving from raw documents at query time, the LLM **incrementally builds and maintains a persistent wiki** — a structured, interlinked collection of markdown files that sits between you and the raw sources. When you add a new source, the LLM doesn't just index it for later retrieval. It reads it, extracts the key information, and integrates it into the existing wiki — updating entity pages, revising topic summaries, noting where new data contradicts old claims, strengthening or challenging the evolving synthesis.

This is the key difference: **the wiki is a persistent, compounding artifact.** The cross-references are already there. The contradictions have already been flagged. The synthesis already reflects everything you've read. The wiki keeps getting richer with every source you add and every question you ask.

You never (or rarely) write the wiki yourself — the LLM writes and maintains all of it. You're in charge of sourcing, exploration, and asking the right questions. The LLM does all the grunt work — the summarizing, cross-referencing, filing, and bookkeeping.

## Architecture

**Raw sources** — your curated collection of source documents. Immutable — the LLM reads from them but never modifies them.

**The wiki** — a directory of LLM-generated markdown files. Summaries, entity pages, concept pages, comparisons, an overview, a synthesis. The LLM owns this layer entirely.

**The schema** — a document (e.g. CLAUDE.md) that tells the LLM how the wiki is structured, what the conventions are, and what workflows to follow.

## Operations

**Ingest.** You drop a new source into the raw collection and tell the LLM to process it. The LLM reads the source, discusses key takeaways with you, writes a summary page, updates the index, updates relevant entity and concept pages, and appends an entry to the log.

**Query.** You ask questions against the wiki. The LLM searches for relevant pages, reads them, and synthesizes an answer with citations. Good answers can be filed back into the wiki as new pages.

**Lint.** Periodically ask the LLM to health-check the wiki: contradictions, stale claims, orphan pages, missing cross-references, data gaps.

## Indexing and logging

**index.md** — content-oriented catalog of everything in the wiki. Each page with a link and one-line summary. Organized by category.

**log.md** — chronological append-only record of ingests, queries, and lint passes.

## Why this works

The tedious part of maintaining a knowledge base is the bookkeeping. Humans abandon wikis because the maintenance burden grows faster than the value. LLMs don't get bored, don't forget to update a cross-reference, and can touch 15 files in one pass. The wiki stays maintained because the cost of maintenance is near zero.

The human's job is to curate sources, direct the analysis, ask good questions, and think about what it all means. The LLM's job is everything else.
