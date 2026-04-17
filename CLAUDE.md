# Buckett Workspace

## Overview

This is the master workspace for **Buckett Colee** — managing client work, internal HHL (HardHat Launch) agency projects, and experiments.

## Workspace Structure

```
buckett-workspace/
├── Client-Work/           # All client projects
├── HHL-Stuff/              # Internal HHL agency work
│   ├── Harvee/             # Harvee product/project
│   ├── Offers/             # Agency offer materials
│   └── Brand-Assets/       # Brand resources, logos, templates
├── Other/                  # Experiments and one-off projects
└── .claude/
    ├── skills/             # Reusable skills (empty — to be built)
    ├── agents/             # Autonomous agents (empty)
    └── commands/           # Custom commands (empty)
```

## About HardHat Launch

Marketing agency for excavation and construction companies.
Services: Website Dev, SEO, Social Media, Marketing Campaigns, Business Optimization

## Skills Being Built (Priority Order)

### Priority 1 — Initial Infrastructure
- **Claude Code Setup** — Initial configuration

### Priority 2 & 3 — Content & Workflow Automation
- **Better PDFs, Pitch Decks & Reports** — Client-facing documents
- **Meeting Notes** — Parse Google Meets, auto-draft work

### Priority 4 — Design & Visualization
- **Mindmaps & Miro Boards** — Visual thinking tools
- **Web Designer** — Landing page design and split-testing

### Priority 5 — Specialized AI Tooling
- **AI Ads Factory** — Ad image generation
- **Scraping Tool** — Web data collection
- **Lead Segmentation Agent** — B2B lead processing
- **SEO Automation** — Automated SEO workflows

### Priority 6 — Strategy & Interactive Features
- **Ads Strategy** — Research, planning, analysis
- **Booking Widget** — Instant online booking tool

### Priority 7 — Outreach & Sales Optimization
- **Pitch Sender** — Mass customized outreach
- **Sales Process** — Client sales workflow optimization

## Skills Folder

All skills will be stored in `.claude/skills/` as they're built. Run `/skills` to see what's available.

## Workspace Conventions

- Each client gets their own folder under `Client-Work/`
- Brand assets go in `HHL-Stuff/Brand-Assets/`
- Experiments go in `Other/`
