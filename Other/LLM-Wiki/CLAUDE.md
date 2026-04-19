# LLM Wiki — HardHat Launch Knowledge Base

## Overview

This wiki follows the [LLM Wiki pattern](https://github.com/karpathy/llm-wiki) — a persistent, compounding knowledge base maintained by the LLM. Raw sources live in `raw-sources/`, the curated wiki in `wiki/`.

## Three Layers

```
raw-sources/  →  wiki/  →  THIS CLAUDE.md (schema)
   immutable      LLM-owned    conventions
```

## Schema Conventions

### Page Naming
- `YYYY-MM-DD-topic-slug.md` for source summaries and logs
- `topic-entities.md` for entity pages (people, companies, projects)
- `topic-concepts.md` for concept pages (ideas, strategies, processes)
- `topic-comparisons.md` for comparison pages

### Frontmatter (required on every page)
```yaml
---
created: YYYY-MM-DD
updated: YYYY-MM-DD
tags: [tag1, tag2]
source-count: 0
summary: One-line description
---
```

### Wiki Structure
```
wiki/
├── index.md              # Catalog of all wiki pages
├── log.md                # Append-only chronological log
├── entities/             # People, companies, projects
├── concepts/             # Ideas, strategies, processes
├── sources/              # Source summaries
├── syntheses/             # Cross-page analyses
└── comparisons/          # Comparison tables
```

## Workflows

### Ingest
1. Drop source file in `raw-sources/`
2. LLM reads source, extracts key information
3. LLM creates/updates relevant wiki pages
4. LLM updates `index.md` and appends to `log.md`

### Query
1. Search `index.md` for relevant pages
2. Read relevant pages
3. Synthesize answer with citations
4. If valuable, file answer as new wiki page

### Lint (periodic)
- Check for contradictions between pages
- Flag stale claims superseded by new sources
- Find orphan pages with no inbound links
- Identify concepts without their own page
- Suggest missing cross-references and data gaps

## Source Types
- Meeting transcripts (`.md`, `.txt`)
- Articles and research (`.md`, `.pdf` via text extraction)
- Notes and brainstorms (`.md`)
- Client documents (`.md`, `.docx` via text extraction)

## Output Formats
Queries can be answered as:
- Markdown page (default)
- Comparison table
- Marp slide deck
- Dataview query results

## Key Files
- `wiki/index.md` — Start here. Full catalog of wiki contents.
- `wiki/log.md` — Timeline of all ingests, queries, and lint passes.
