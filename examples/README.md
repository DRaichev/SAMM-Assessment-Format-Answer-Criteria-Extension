# Assessment Answer Criteria Extension Examples

This directory contains example JSON files for the Assessment Answer Criteria extension.

## Valid Examples

### `assessment-answer-criteria-valid.json`

A complete, valid example demonstrating:
- Multiple element codes (`G-SM-A-1`, `G-SM-A-2`, `D-TA-B-1`)
- A mix of `true` and `false` checkbox states
- Elements with several criteria and elements with a single criterion

This file passes all JSON Schema validation rules.

## Invalid Examples

These examples demonstrate common validation errors:

### `assessment-answer-criteria-invalid-missing-fields.json`

**Error:** Missing required `answerCriteria` field

**Why it fails:** The extension MUST contain at least the three required fields (`name`, `version`, `answerCriteria`).

### `assessment-answer-criteria-invalid-structure.json`

**Errors:**
1. `checkbox_0` value is the string `"yes"` instead of a boolean
2. `checkbox_1` value is the number `1` instead of a boolean
3. Element `D-TA-B-1` has an empty criteria map (`minProperties: 1`)

**Schema violation:**
```json
{"checkbox_0": "yes"}   // type: boolean - INVALID
{"checkbox_1": 1}       // type: boolean - INVALID
{}                       // minProperties: 1 - INVALID
```

## When to Use the Extension

This extension is **only used when needed**: an exporter MUST omit it entirely when no element has any recorded criteria checkbox states. Assessments that record only scores will not include this extension at all.
