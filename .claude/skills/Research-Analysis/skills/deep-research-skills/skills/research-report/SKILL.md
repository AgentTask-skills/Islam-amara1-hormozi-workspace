---
name: research-report
user-invocable: true
description: Summarize deep research results into markdown report.
allowed-tools: Read, Write, Glob, Bash, AskUserQuestion
---

# Research Report - Summary Report

## Trigger
`/research-report`

## Workflow

### Step 1: Locate Results
Find `*/outline.yaml`, read topic and output_dir config.

### Step 2: Scan Summary Fields
Read all JSON results, extract fields suitable for TOC:
- Numeric or short metrics (stars, citations, scores)
- Ask user which fields to display in TOC

### Step 3: Generate Report
Generate `generate_report.py` that:
- Reads all JSON from output_dir
- Reads fields.yaml for structure
- Covers all field values, skips [uncertain] values
- Skips fields in uncertain array
- Generates markdown with TOC + anchor links + detailed content

TOC format:
```
1. [Item Name](#item-name) - summary_field1: value | summary_field2: value
```

### Step 4: Execute
Run `python {topic}/generate_report.py`

## Output
- `{topic}/generate_report.py`
- `{topic}/report.md`
