---
name: research-add-fields
user-invocable: true
description: Add field definitions to existing research outline.
allowed-tools: Bash, Read, Write, Glob, WebSearch, Task, AskUserQuestion
---

# Research Add Fields - Supplement Research Fields

## Trigger
`/research-add-fields`

## Workflow

### Step 1: Auto-locate Fields
Find `*/fields.yaml` in current working directory, auto-read existing fields.

### Step 2: Get Supplement Source
Ask user to choose:
- User direct input: Provide field names and descriptions
- Web Search: Launch agent to search common fields in domain

### Step 3: Display and Confirm
- Display suggested new fields
- User confirms which to add
- User specifies field category and detail_level

### Step 4: Save Update
Append confirmed fields to fields.yaml.
