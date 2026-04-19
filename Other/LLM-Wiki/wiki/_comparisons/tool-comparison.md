---
created: 2026-04-19
updated: 2026-04-19
tags: [comparison, tools, vector-db, pkb]
source-count: 2
summary: Comparison of Pinecone vs Obsidian for personal knowledge base use cases
---

# Pinecone vs Obsidian — PKB Comparison

## When to Use Each

| Use Case | Tool | Why |
|----------|------|-----|
| Personal Knowledge Base | **Obsidian** | Complete PKB tool, graph view, backlinks, local markdown |
| Semantic search at scale (millions of vectors) | **Pinecone** | Vector DB, not a user-facing product |
| RAG pipeline for AI application | **Pinecone** | Backend component for LLM context injection |
| Browseable second brain | **Obsidian** | Designed for human exploration |
| Image/ad creative similarity search | **Pinecone** | Mathematical vector matching at scale |

## Key Distinction

- **Obsidian** = your personal Wikipedia — browse, read, explore connections
- **Pinecone** = a search engine's brain — finds mathematically similar vectors for AI pipelines

## Decision

For HardHat Launch's PKB: **Start with Obsidian**. Add Pinecone only when building AI products that need vector search at scale (Lead Segmentation Agent, SEO Automation).

## Sources
- Client conversation 2026-04-19
- Karpathy LLM Wiki pattern document
