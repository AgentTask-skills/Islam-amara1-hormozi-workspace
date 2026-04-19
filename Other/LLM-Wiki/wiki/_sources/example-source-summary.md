---
created: 2026-04-19
updated: 2026-04-19
tags: [source, example, pattern]
source-count: 1
summary: Summary of Karpathy's LLM Wiki pattern document
---

# LLM Wiki Pattern — Source Summary

## Source
Karpathy's "LLM Wiki" pattern document shared by client on 2026-04-19.

## Key Takeaways

1. **Three-layer architecture**: Raw sources → Wiki → Schema
2. **Persistent compounding**: Wiki is maintained incrementally, not re-derived on every query
3. **LLM does bookkeeping**: Cross-references, contradiction detection, linting
4. **Query answers filed as pages**: Explorations compound into the wiki
5. **log.md** enables timeline queries: `grep "^## \[" log.md | tail -5`

## Key Decisions Captured

- Obsidian chosen over Pinecone for PKB (Pinecone is vector DB infrastructure, not a PKB tool)
- Raw transcripts = archives; curated notes = knowledge
- Atomic note principle: one concept per page, linked, not duplicated

## Related Pages
- [_concepts/llm-wiki-pattern.md](../_concepts/llm-wiki-pattern.md)
- [_syntheses/example-synthesis.md](../_syntheses/example-synthesis.md)
