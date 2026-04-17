---
name: deep-research
user-invocable: true
description: Conduct structured research with outline generation and deep investigation phases. Use for academic research, technology comparison, market research, or due diligence.
allowed-tools: Read, Write, Glob, Bash, WebSearch, Task, AskUserQuestion
---

# Deep Research Skill for Claude Code

A structured two-phase research workflow: outline generation then deep investigation.

## Commands

| Command | Description |
|---------|-------------|
| `/research` | Generate research outline with items and fields |
| `/research-add-items` | Add more research items to existing outline |
| `/research-add-fields` | Add more field definitions to existing outline |
| `/research-deep` | Deep research each item with parallel agents |
| `/research-report` | Generate markdown report from JSON results |

## Workflow Overview

```
/research <topic>
  → Creates topic_slug/outline.yaml + topic_slug/fields.yaml

/research-deep
  → Launches web-search-agent for each item
  → Outputs topic_slug/results/*.json

/research-report
  → Generates topic_slug/report.md
```

## Web Search Agent

This skill uses a `web-search-agent` for deep investigation. It must be installed:

```bash
mkdir -p ~/.claude/agents
cp agents/web-search-agent.md ~/.claude/agents/
cp -r agents/web-search-modules ~/.claude/agents/
pip install pyyaml
```

**Sources**: GitHub Issues, Reddit, Stack Overflow, Hacker News, Official Docs, Google Scholar, and more based on research type.
