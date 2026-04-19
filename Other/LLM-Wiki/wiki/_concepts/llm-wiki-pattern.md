---
created: 2026-04-19
updated: 2026-04-19
tags: [concept, pattern, methodology]
source-count: 1
summary: Persistent compounding wiki pattern where LLM maintains cross-references and consistency
---

# LLM Wiki Pattern

The LLM Wiki is a three-layer architecture for building personal knowledge bases that compound over time.

## Three Layers

1. **Raw Sources** — immutable source documents (articles, transcripts, notes)
2. **Wiki** — LLM-generated markdown pages with summaries, entity pages, concept pages
3. **Schema** — CLAUDE.md defining conventions and workflows

## Key Insight

Most RAG systems rediscover knowledge from scratch on every query. The wiki pattern instead:
- Compiles knowledge once into structured pages
- Maintains cross-references automatically
- Notes contradictions as new sources arrive
- Synthesizes answers from pre-computed connections

## Core Workflows

- **Ingest**: Source added → LLM updates relevant wiki pages → log entry appended
- **Query**: Search index → read relevant pages → synthesize answer → optionally file as new page
- **Lint**: Health-check for contradictions, orphans, stale claims, missing links

## Why It Scales

The tedious part of knowledge bases isn't reading or thinking — it's bookkeeping. Cross-references, consistency, summaries, contradiction detection. Humans abandon wikis because maintenance grows faster than value. LLMs don't get bored and can touch 15 files in one pass.

## Tools

- **Obsidian** — local vault for browsing, graph view, backlinks
- **index.md** — flat catalog sufficient at moderate scale (~100 sources)
- **qmd** — optional local search engine with BM25/vector hybrid when index.md is too slow

## Source

- [Karpathy's LLM Wiki](https://github.com/karpathy/llm-wiki)
