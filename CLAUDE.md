# CLAUDE.md

Guidance for Claude Code when working in the hummbl-rubric-templates repository.

## Project

**hummbl-rubric-templates** - Reusable evaluation rubric templates for HUMMBL governance and analysis contexts. Provides standardized three-layer evaluation methodology (hard gates → weighted dimensions → validation notes) with HUMMBL-aligned categories.

## Repository Structure

```
hummbl-rubric-templates/
├── schema/          # Master template schema and validation rules
├── templates/       # Context-specific evaluation templates
├── presets/         # Weighting and hard gate configurations
├── examples/         # Example evaluations with scores
├── tools/           # Template validation and generation tools
└── docs/            # Design principles and methodology documentation
```

## Key Conventions

### Template Format
- All templates use YAML format
- Templates must follow the master schema in `schema/hummbl-rubric-master.yaml`
- Template version must be specified in the template header
- Parameters section must be customized for each evaluation context

### Three-Layer Architecture
1. **Hard gates**: Binary pass/fail with score caps (40-75 range)
2. **Weighted dimensions**: Explicit weights summing to 100
3. **Validation notes**: What remains unproven

### Category Weights
- Framework fidelity: 10-20% (higher for compliance contexts)
- Applied transformation: 10-20% (higher for analysis contexts)
- Evidence quality: 10-15% (always critical)
- Governance process: 5-15% (varies by context)
- Stakeholder control: 5-15% (higher for interactive contexts)
- Risk containment: 5-15% (higher for risk assessment contexts)
- Useful density: 5-15% (attention cost awareness)
- Artifact utility: 5-15% (reusability focus)
- Truth-seeking: 5-10% (epistemic rigor)
- Adaptability: 0-10% (optional, for interactive contexts)
- External validity: 0-10% (optional, for operational contexts)

## Common Tasks

### Creating a New Template

1. Copy the master schema: `cp schema/hummbl-rubric-master.yaml templates/my-template.yaml`
2. Customize the `parameters` section for your context
3. Select appropriate weighting preset from `presets/weighting/`
4. Select appropriate hard gate preset from `presets/hard-gates/`
5. Customize scoring anchors for context-specific dimensions
6. Validate using `tools/template-validator.py`

### Validating a Template

```bash
python tools/template-validator.py templates/my-template.yaml
```

### Generating a Rubric from Template

```bash
python tools/rubric-generator.py templates/my-template.yaml presets/weighting/governance-compliance.yaml presets/hard-gates/strict-compliance.yaml
```

### Calculating Scores from Evaluation Data

```bash
python tools/score-calculator.py evaluation-data.yaml
```

## Design Principles

### 1. Canon Fidelity
- Framework fidelity is a high-weight category
- Source verification required for all claims
- Canonical registry validation for model/code references

### 2. Epistemic Rigor
- Truth-seeking dimension penalizes overclaiming
- Proof/demonstration distinction explicitly required
- Uncertainty disclosure mandatory

### 3. Attention Cost Awareness
- Useful density as first-class category
- Scoring anchors penalize bloat and verbosity
- Compression responsiveness for interactive contexts

### 4. HUMMBL Alignment
- Categories map to HUMMBL governance framework
- Framework compliance → NIST/ISO/EU AI Act adherence
- Governance process → ADRs, bus receipts, stakeholder approval
- Evidence quality → Citation validation, source verification

## Related Documentation

- `docs/design-principles.md` - Detailed rubric design methodology
- `docs/template-schema.md` - Master template schema documentation
- `docs/research/meta-evaluation.md` - How to evaluate rubrics using meta-evaluation methodology
- `docs/version-history.md` - Template version history

## Integration with HUMMBL Systems

### Cognitive Ledger
- Post evaluation results with template reference
- Tag with evaluation context and score
- Include rubric version for traceability

### Governance Bus
- Post evaluation completion with score and findings
- Use message types: STATUS, DECISION, BLOCKED
- Include template reference in message

### Evidence Packs
- Include rubric results in compliance evidence packs
- Reference template version for audit trail

### ADR Process
- Use rubric to evaluate ADR quality before acceptance
- Include rubric evaluation in ADR metadata

## Testing

Run tests before committing:

```bash
python -m pytest tests/
```

## Commit Conventions

- Use conventional commits: `feat:`, `fix:`, `docs:`, `refactor:`, `test:`
- Reference template or schema being modified
- Include issue or ADR reference if applicable

## Related Repositories

- **hummbl-io/base120**: Base120 mental models and registry (source of framework fidelity requirements)
- **hummbl-io/founder-mode**: Internal ops platform (governance process reference)
- **hummbl-io/arcana**: Multi-lens perspective generator (analysis quality reference)
