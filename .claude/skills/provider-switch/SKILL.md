---
name: provider-switch
description: Use when switching between AI API providers (MiniMax, Anthropic) for Claude Code mid-session
---

# Provider Switch

Switch Claude Code between MiniMax and Anthropic API providers instantly.

## Overview

Mid-session provider switching via `cc-switch` CLI. Updates credentials in `~/.claude/settings.json`. Restart required for env var changes.

## Commands

| Command | Action |
|---------|--------|
| `/provider-switch minimax` | Switch to MiniMax |
| `/provider-switch anthropic` | Switch to Anthropic |
| `/provider-switch status` | Show current provider |
| `/provider-switch list` | List all configured providers |

## How It Works

1. Invokes `cc-switch --app claude provider switch <target>`
2. Updates `~/.claude/settings.json` with provider credentials
3. Displays restart reminder if env vars changed

## Providers

| Provider | API URL |
|----------|---------|
| minimax-1 | https://api.minimax.io/anthropic |
| anthropic-1 | https://api.anthropic.com |

## Requirements

- `cc-switch` CLI installed and configured
- At least one provider already configured

## Common Issues

| Symptom | Fix |
|---------|-----|
| "provider not found" | Run `cc-switch provider add` first |
| Env vars not picked up | Restart Claude Code after switching |
| Auth failure | Verify API key valid with `cc-switch provider verify` |