---
name: schema
description: Schema for LLM wiki memory system — guides how AI maintains knowledge base
type: reference
---

# Wiki Schema

## Purpose

Build persistent wiki for compounding knowledge around business frameworks, strategies, and methodologies.

## Three Layers

1. **raw/** — immutable source documents (PDFs, notes, articles)
2. **wiki/** — LLM-generated markdown pages (summaries, concepts, entity pages)
3. **index.md** + **log.md** — navigation and chronology

## Wiki Page Types

- **concept/** — principles, frameworks, methodologies
- **entity/** — people, companies, competitors, tools
- **source/** — summaries of ingested documents
- **log.md** — chronological record of all actions
- **index.md** — catalog of all wiki pages

## Ingest Workflow

1. Place source in `raw/`
2. AI reads source, extracts key info
3. AI creates/updates wiki pages:
   - Summary page in `wiki/source/`
   - Entity pages for key people/companies
   - Concept pages for key principles
   - Updates index.md
   - Appends to log.md
4. Cross-reference with existing wiki pages

## Query Workflow

1. Answer question using wiki pages
2. If answer is valuable, file it back as new wiki page
3. Syntheses and comparisons always get filed

## Page Format

```markdown
---
title: Page Name
tags: [concept, offers, framework]
created: 2026-04-25
source: source_file.pdf
---

# Page Name

## Key Points
- point 1
- point 2

## Connections
- [[related-page]] — why related

## Source Excerpt
> relevant quote from source
```

## Conventions

- Use `[[page-name]]` for internal wiki links
- Each page has YAML frontmatter with tags
- One-line summaries in index.md for every page
- Log entries: `## [2026-04-25] action | Description`
- Never modify raw sources
- Never delete wiki pages — mark stale instead

## Directory Structure

```
memory/
├── raw/              # source documents
├── wiki/
│   ├── concept/      # principles, frameworks
│   ├── entity/       # people, companies, tools
│   ├── source/       # ingested document summaries
├── index.md          # all pages catalog
└── log.md            # action history
```
