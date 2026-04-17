---
name: research
user-invocable: true
allowed-tools: Read, Write, Glob, WebSearch, Task, AskUserQuestion
description: Conduct preliminary research on a topic and generate research outline.
---

# Research - Preliminary Research

## Trigger
`/research <topic>`

## Workflow

### Step 1: Generate Initial Framework
Use model's knowledge to generate:
- Main research objects/items list
- Suggested research field framework

Output for confirmation via AskUserQuestion:
- Need to add/remove items?
- Does field framework meet requirements?

### Step 2: Web Search Supplement
Ask user for time range (last 6 months, since 2024, unlimited).

Launch web-search-agent with this prompt template:
```
## Task
Research topic: {topic}
Current date: {YYYY-MM-DD}

Based on the following initial framework, supplement latest items and recommended research fields.

## Existing Framework
{step1_output}

## Goals
1. Verify if existing items are missing important objects
2. Supplement items based on missing objects
3. Continue searching for {topic} related items within {time_range} and supplement
4. Supplement new fields

## Output Requirements
Return structured results directly (do not write files):

### Supplementary Items
- item_name: Brief explanation (why it should be added)
...

### Recommended Supplementary Fields
- field_name: Field description (why this dimension is needed)
...

### Sources
- [Source1](url1)
- [Source2](url2)
```

### Step 3: Merge and Generate Files
Merge outputs, generate:

**outline.yaml**:
```yaml
topic: {topic}
items: [list of research objects]
execution:
  batch_size: {number of parallel agents}
  items_per_agent: {items per agent}
  output_dir: ./results
```

**fields.yaml**:
- Field categories and definitions
- Each field: name, description, detail_level (brief/moderate/detailed)
- uncertain: reserved fields, auto-filled in deep phase

### Step 4: Output
- Create directory: `./{topic_slug}/`
- Save: `outline.yaml` and `fields.yaml`
- Show to user for confirmation

## Output Path
```
{current_working_directory}/{topic_slug}/
  ├── outline.yaml    # items list + execution config
  └── fields.yaml     # field definitions
```

## Follow-up
- `/research-add-items` - Supplement items
- `/research-add-fields` - Supplement fields
- `/research-deep` - Start deep research
