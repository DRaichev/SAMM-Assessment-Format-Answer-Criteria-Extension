# Assessment Answer Criteria Extension Documentation

This directory contains the complete specification and validation tools for the **Assessment Answer Criteria Extension** for the SAMM Assessment Format.

## 📁 Files

| File | Description |
|------|-------------|
| **[assessment-answer-criteria-extension.md](./assessment-answer-criteria-extension.md)** | Complete specification and usage guide |
| **[assessment-answer-criteria-extension.schema.json](./assessment-answer-criteria-extension.schema.json)** | JSON Schema (Draft 2020-12) for validation |
| **[examples/](./examples/)** | Example JSON files (valid and invalid) |

## 🚀 Quick Start

### What is this extension?

The Assessment Answer Criteria extension preserves the individual quality criteria checkbox states attached to each assessment answer. The core `.samm` schema only carries a summary `answerScore` per element; this extension adds the per-criterion booleans so that the full evaluator workflow survives a round-trip.

### Extension Structure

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

### Key Features

- **Lossless Round-Trip**: Per-criterion checkbox states survive export → import
- **SAMM-Compatible**: Pure addition to the core schema — SAMM-only readers ignore it
- **Only When Needed**: An exporter MUST omit the extension when no element has criteria

### Validation

Validate your extension data using the provided JSON Schema:

```bash
# Using Node.js (ajv-cli)
npm install -g ajv-cli
ajv validate -s assessment-answer-criteria-extension.schema.json -d your-data.json

# Using Python
pip install jsonschema
python -c "
import json
from jsonschema import validate
schema = json.load(open('assessment-answer-criteria-extension.schema.json'))
data = json.load(open('your-data.json'))
validate(data, schema)
print('Valid!')
"
```

## 📚 Documentation

### Full Specification

Read the complete specification: [assessment-answer-criteria-extension.md](./assessment-answer-criteria-extension.md)

It includes:
- Why this extension exists
- Detailed structure definition
- Read/write semantics for exporters and importers
- Schema validation rules
- Future considerations

### Examples

See the [examples/](./examples/) directory for:
- ✅ Valid extension data
- ❌ Invalid examples with explanations

## 🔗 Related

- [SAMM Assessment Format Repository](https://github.com/DRaichev/SAMM-Assessment-Format) — main assessment format schema and specification
- [Assessment Framework Extension](https://github.com/DRaichev/SAMM-Assessment-Format-Framework-Extension) — identifies which framework was used for the assessment

## 📝 Version

**Current Version:** 1.0.0

## 🛠️ Implementation

This extension is implemented in [Codific Sammy](https://sammy.codific.com/) in `src/Service/AssessmentExchangeService.php`:
- Export functionality in `exportSammTarget()` — collects criteria from each answer keyed by element code
- Import functionality in `importCriteria()` — applies the boolean states back to each answer
