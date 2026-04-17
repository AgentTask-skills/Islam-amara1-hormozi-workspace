---
name: research-deep
user-invocable: true
description: Read research outline, launch independent agent for each item for deep research.
allowed-tools: Bash, Read, Write, Glob, WebSearch, Task
---

# Research Deep - Deep Research

## Trigger
`/research-deep`

## Workflow

### Step 1: Auto-locate Outline
Find `*/outline.yaml`, read items list and execution config.

### Step 2: Resume Check
- Check completed JSON files in output_dir
- Skip completed items

### Step 3: Batch Execution
- Batch by batch_size (user approval before next batch)
- Each agent handles items_per_agent items
- Launch web-search-agent in background

Prompt template for each item:
```
## Task
Research {item_related_info}, output structured JSON to {output_path}

## Field Definitions
Read {fields_path} to get all field definitions

## Output Requirements
1. Output JSON according to fields defined in fields.yaml
2. Mark uncertain field values with [uncertain]
3. Add uncertain array at the end of JSON, listing all uncertain field names
4. All field values must be in English

## Output Path
{output_path}

## Validation
After completing JSON output, run validation:
python ~/.claude/skills/deep-research/skills/research/validate_json.py -f {fields_path} -j {output_path}
```

### Step 4: Wait and Monitor
- Wait for current batch to complete
- Launch next batch
- Display progress

### Step 5: Summary
After all complete, output:
- Completion count
- Failed/uncertain items
- Output directory

## Agent Config
- Background execution: Yes
- Task Output: Disabled
- Resume support: Yes
