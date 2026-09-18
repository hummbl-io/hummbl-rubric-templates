# AGENTS.md

## Identity

- **Name**: hummbl-rubric-templates
- **Description**: Reusable evaluation rubric templates for HUMMBL governance and analysis contexts
- **Version**: 1.0

## Purpose

This repository provides standardized evaluation rubric templates for:
- NIST AI RMF compliance evaluations
- Base120 protocol run evaluations
- Agent coordination evaluations
- ISO 42001 compliance evaluations
- EU AI Act compliance evaluations
- Other HUMMBL governance and analysis contexts

## Key Features

- **Three-layer architecture**: Hard gates → Weighted dimensions → Validation notes
- **HUMMBL-aligned categories**: Framework compliance, governance process, evidence quality, risk containment
- **Configurable presets**: Weighting and hard gate configurations for different contexts
- **Template library**: Pre-built templates for common evaluation contexts
- **Self-improving system**: Rubrics can be evaluated using meta-evaluation methodology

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

## Design Principles

### 1. Three-Layer Architecture
- **Layer 1**: Hard gates (fatal correctness → score caps)
- **Layer 2**: Weighted dimensions (0-100 scale with explicit weights)
- **Layer 3**: Validation notes (what remains unproven)

### 2. HUMMBL Alignment
- Categories map to HUMMBL governance framework
- Framework compliance → NIST/ISO/EU AI Act adherence
- Governance process → ADRs, bus receipts, stakeholder approval
- Evidence quality → Citation validation, source verification

### 3. Canon Fidelity
- Framework fidelity is a high-weight category (15-20%)
- Source verification required for all claims
- Canonical registry validation for model/code references

### 4. Epistemic Rigor
- Truth-seeking dimension penalizes overclaiming
- Proof/demonstration distinction explicitly required
- Uncertainty disclosure mandatory

### 5. Attention Cost Awareness
- Useful density as first-class category (10-15%)
- Scoring anchors penalize bloat and verbosity
- Compression responsiveness for interactive contexts

## Core Categories

| Category | Typical Weight | Description |
|---|---|---|
| Framework fidelity | 10-20% | Adherence to framework requirements |
| Applied transformation | 10-20% | Quality of framework application |
| Evidence quality | 10-15% | Source verification and citation accuracy |
| Governance process | 5-15% | Adherence to governance process |
| Stakeholder control | 5-15% | Preservation of stakeholder authority |
| Risk containment | 5-15% | Risk identification and mitigation |
| Useful density | 5-15% | Value density relative to attention cost |
| Artifact utility | 5-15% | Reusability of produced artifacts |
| Truth-seeking | 5-10% | Uncertainty disclosure and overclaiming avoidance |
| Adaptability | 0-10% | Ability to handle redirects and changes |
| External validity | 0-10% | Readiness for concrete application |

## Usage

### Quick Start

1. Select a template from `templates/`
2. Customize parameters for your evaluation context
3. Apply appropriate presets from `presets/`
4. Execute evaluation following the rubric
5. Generate required outputs (score, breakdown, strengths, weaknesses, next test)

### Example: NIST AI RMF Compliance

```bash
# Select template
cp templates/nist-ai-rmf-compliance.yaml my-evaluation.yaml

# Customize parameters
# Edit my-evaluation.yaml to set framework version, scope, artifact types

# Apply presets
# Add weighting_preset: "governance_compliance"
# Add hard_gate_preset: "strict_compliance"

# Execute evaluation
# Follow rubric to evaluate NIST compliance artifact
```

## Tools

### Template Validator
```bash
python tools/template-validator.py templates/my-template.yaml
```

### Rubric Generator
```bash
python tools/rubric-generator.py templates/my-template.yaml presets/weighting/governance-compliance.yaml presets/hard-gates/strict-compliance.yaml
```

### Score Calculator
```bash
python tools/score-calculator.py evaluation-data.yaml
```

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

## Meta-Evaluation

The rubric system itself can be evaluated using the meta-evaluation methodology. See `docs/research/meta-evaluation.md` for details on:

- Evaluating rubric quality
- Identifying systematic weaknesses
- Improving rubric design over time
- Creating self-improving evaluation systems

## Version History

- **v1.0** (2026-05-28): Initial release with three-layer architecture, HUMMBL-aligned categories, and template library

## Related Repositories

- **hummbl-io/base120**: Base120 mental models and registry (source of framework fidelity requirements)
- **hummbl-io/founder-mode**: Internal ops platform (governance process reference)
- **hummbl-io/arcana**: Multi-lens perspective generator (analysis quality reference)
