# Assessment Answer Criteria Extension Specification

## Overview

**Extension Name:** `Assessment Answer Criteria`

**Version:** `1.0.0`

**Purpose:** This extension preserves the individual quality criteria checkbox states attached to each assessment answer. SAMM and many other maturity frameworks attach a list of fine-grained criteria to each question; the answer score summarises overall fulfilment, but the individual checkbox states are separate evidence-level data that should not be lost on export/import.

## Files in This Documentation

- **`assessment-answer-criteria-extension.md`** (this file) - Complete specification and usage guide
- **`assessment-answer-criteria-extension.schema.json`** - JSON Schema for validation
- **`examples/`** - Example JSON files demonstrating valid and invalid data

## Why This Extension Exists

The core `.samm` schema records a single `answerScore` per element, which is enough for SAMM-only readers. But during a real evaluation, assessors often track which **individual quality criteria** were satisfied. Many frameworks render these as a list of checkboxes per question. Without this extension those per-criterion states would be lost on export, and an imported `.samm` file could not be reopened with the same evaluation context.

This extension carries those checkbox states alongside the score so a round-trip preserves the full evaluator workflow.

## Structure

```json
{
  "name": "Assessment Answer Criteria",
  "version": "1.0.0",
  "answerCriteria": {
    "G-SM-A-1": {
      "checkbox_0": true,
      "checkbox_1": false,
      "checkbox_2": true
    },
    "G-SM-A-2": {
      "checkbox_0": true,
      "checkbox_1": true
    }
  }
}
```

### Fields

- **name** (string, required): Must be `"Assessment Answer Criteria"`
- **version** (string, required): Version string, currently `"1.0.0"`
- **answerCriteria** (object, required): Dictionary mapping element codes to a map of checkbox identifiers and their boolean states

#### Criteria Map

Each value is an object whose keys are checkbox identifiers (opaque strings produced by the evaluator's UI) and whose values are booleans:

- **key**: Checkbox identifier (any non-empty string)
- **value** (boolean, required): `true` if the criterion was marked as satisfied, `false` otherwise

### When the Extension Is Emitted

An exporter MUST only include an element in `answerCriteria` when at least one criterion checkbox state is recorded for that element's answer. The extension itself MUST be omitted from the `extensions` array when no element has any criteria — typical for assessments that only record scores without checkbox-level evidence.

## Examples

Example files are provided in the [`examples/`](./examples/) directory:
- [`assessment-answer-criteria-valid.json`](./examples/assessment-answer-criteria-valid.json) - Valid extension data
- [`assessment-answer-criteria-invalid-missing-fields.json`](./examples/assessment-answer-criteria-invalid-missing-fields.json) - Invalid: missing required `answerCriteria`
- [`assessment-answer-criteria-invalid-structure.json`](./examples/assessment-answer-criteria-invalid-structure.json) - Invalid: non-boolean criterion value

### Example 1: SAMM-style codes with mixed states

```json
{
  "name": "Assessment Answer Criteria",
  "version": "1.0.0",
  "answerCriteria": {
    "G-SM-A-1": {
      "checkbox_0": true,
      "checkbox_1": false,
      "checkbox_2": true
    },
    "G-SM-A-2": {
      "checkbox_0": true,
      "checkbox_1": true,
      "checkbox_2": false
    },
    "D-TA-B-1": {
      "checkbox_0": false
    }
  }
}
```

### Example 2: Single element

```json
{
  "name": "Assessment Answer Criteria",
  "version": "1.0.0",
  "answerCriteria": {
    "G-SM-A-1": {
      "checkbox_0": true,
      "checkbox_1": false
    }
  }
}
```

## Schema Validation

A JSON Schema (Draft 2020-12) file is provided for validating the extension data: [`assessment-answer-criteria-extension.schema.json`](./assessment-answer-criteria-extension.schema.json)

This schema follows the same conventions as the main [SAMM Assessment Format](https://github.com/DRaichev/SAMM-Assessment-Format) schema.

### Schema Rules

The schema validates:

1. **Required Fields**
   - `name` must be exactly `"Assessment Answer Criteria"` (const)
   - `version` must be `"1.0.0"` (const)
   - `answerCriteria` object must be present with at least one element

2. **Element Codes**
   - Any string can be used as an element code
   - Typically follows format: `BusinessFunction-Practice-Stream-Level`
   - Examples: `G-SM-A-1`, `D-TA-B-2`

3. **Criteria Maps**
   - Each element's value must be an object with at least one criterion (`minProperties: 1`)
   - Every criterion value must be a boolean

4. **No additional top-level properties** allowed (`additionalProperties: false`)

## Read/Write Semantics

### Writers (exporters)

- For each answered element with stored criteria checkbox states, emit a map under `answerCriteria[<element code>]`.
- Skip elements with no recorded criteria — they would produce an empty object that fails `minProperties: 1`.
- Omit the entire extension (do not append it to `extensions[]`) when no element has any criteria.

### Readers (importers)

- For each element code in `answerCriteria`, look up the corresponding answer in the imported assessment and apply the checkbox states.
- Unknown checkbox identifiers (criteria that no longer exist in the destination framework) should be ignored gracefully.

## Future Considerations

### Potential Extensions

1. **Per-criterion metadata** — fields like `evidence`, `comment`, `evaluatedAt` could be added by switching the boolean value to an object (a future major-version change).
2. **Schema versioning** — non-breaking additions go to `1.x`; structural changes would bump to `2.0.0`.

### Compatibility

This extension is purely additive to the core SAMM assessment format. SAMM-only readers ignore unknown extensions and continue to operate on the core `answers` array.
