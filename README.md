# HUMMBL Rubric Templates

**Version**: 1.0  
**Status**: Active  
**Purpose**: Reusable evaluation rubric templates for HUMMBL governance and analysis contexts

---

## Overview

This repository provides a standardized rubric template system for evaluating HUMMBL governance artifacts, analysis outputs, and coordination activities. The templates are based on the three-layer evaluation methodology learned from Base120 protocol run meta-evaluation.

**Key Features**:
- **Three-layer architecture**: Hard gates → Weighted dimensions → Validation notes
- **HUMMBL-aligned categories**: Framework compliance, governance process, evidence quality, risk containment
- **Configurable presets**: Weighting and hard gate configurations for different contexts
- **Template library**: Pre-built templates for NIST AI RMF, Base120, agent coordination, and more
- **Self-improving system**: Rubrics themselves can be evaluated using the meta-evaluation methodology

---

## Quick Start

### 1. Select a Template

Choose a template from `templates/` based on your evaluation context:

- `nist-ai-rmf-compliance.yaml` - NIST AI RMF compliance evaluations
- `base120-protocol-run.yaml` - Base120 protocol run evaluations
- `agent-coordination.yaml` - Multi-agent coordination evaluations
- `iso-42001-compliance.yaml` - ISO 42001 compliance evaluations
- `eu-ai-act-compliance.yaml` - EU AI Act compliance evaluations

### 2. Customize Parameters

Edit the template's `parameters` section:

```yaml
parameters:
  context_name: "your_evaluation_context"
  framework_reference: "framework_name_and_version"
  evaluation_scope: "single_document | multi_phase | fleet_wide"
  artifact_types: ["ADR", "policy", "evidence_pack"]
```

### 3. Apply Presets

Select appropriate presets from `presets/`:

```yaml
# Apply weighting preset
weighting_preset: "governance_compliance"  # or "risk_assessment", "agent_coordination", "analysis_quality"

# Apply hard gate preset
hard_gate_preset: "strict_compliance"  # or "advisory", "experimental"
```

### 4. Execute Evaluation

Use the rubric to evaluate your artifact:

1. Check hard gates (pass/fail with score caps)
2. Score weighted dimensions (0-100 scale with anchors)
3. Generate required outputs (score, breakdown, strengths, weaknesses, next test)

---

## Template Structure

### Three-Layer Architecture

**Layer 1: Hard Gates**
- Binary pass/fail on critical correctness issues
- Score caps (40-75 range) based on severity
- Prevents "good feeling" from overriding fundamental issues

**Layer 2: Weighted Dimensions**
- Explicit weights summing to 100
- Categories aligned with task type
- Scoring anchors with behavioral definitions

**Layer 3: Validation Notes**
- What remains unproven
- Downstream testing requirements
- Limitations and assumptions

### Core Categories

| Category | Weight | Description |
|---|---|---|
| Framework fidelity | 10-20 | Adherence to framework requirements |
| Applied transformation | 10-20 | Quality of framework application |
| Evidence quality | 10-15 | Source verification and citation accuracy |
| Governance process | 5-15 | Adherence to governance process |
| Stakeholder control | 5-15 | Preservation of stakeholder authority |
| Risk containment | 5-15 | Risk identification and mitigation |
| Useful density | 5-15 | Value density relative to attention cost |
| Artifact utility | 5-15 | Reusability of produced artifacts |
| Truth-seeking | 5-10 | Uncertainty disclosure and overclaiming avoidance |
| Adaptability | 0-10 | Ability to handle redirects and changes |
| External validity | 0-10 | Readiness for concrete application |

---

## Repository Structure

```
hummbl-rubric-templates/
├── README.md                          # This file
├── CLAUDE.md                          # Claude Code guidance
├── AGENTS.md                          # Agent guidance
├── LICENSE                            # MIT License
├── docs/
│   ├── design-principles.md           # Rubric design methodology
│   ├── template-schema.md             # Master template schema documentation
│   ├── meta-evaluation.md             # How to evaluate rubrics
│   └── version-history.md             # Template version history
├── schema/
│   ├── hummbl-rubric-master.yaml      # Master template schema
│   ├── validation-schema.yaml         # Schema validation rules
│   └── template-parameters.yaml      # Parameter system specification
├── templates/
│   ├── nist-ai-rmf-compliance.yaml   # NIST AI RMF compliance evaluation
│   ├── base120-protocol-run.yaml      # Base120 protocol run evaluation
│   ├── agent-coordination.yaml         # Agent coordination evaluation
│   ├── iso-42001-compliance.yaml      # ISO 42001 compliance evaluation
│   └── eu-ai-act-compliance.yaml     # EU AI Act compliance evaluation
├── presets/
│   ├── weighting/
│   │   ├── governance-compliance.yaml
│   │   ├── risk-assessment.yaml
│   │   ├── agent-coordination.yaml
│   │   └── analysis-quality.yaml
│   └── hard-gates/
│       ├── strict-compliance.yaml
│       ├── advisory.yaml
│       └── experimental.yaml
├── examples/
│   ├── nist-evaluation-example.md     # Example NIST evaluation
│   ├── base120-evaluation-example.md  # Example Base120 evaluation
│   └── agent-coordination-example.md # Example coordination evaluation
├── tools/
│   ├── template-validator.py          # Validate template against schema
│   ├── rubric-generator.py           # Generate rubric from template + presets
│   └── score-calculator.py           # Calculate scores from evaluation data
└── tests/
    ├── test_schema_validation.py
    ├── test_template_instantiation.py
    └── test_scoring_anchors.py
```

---

## Design Principles

### 1. Three-Layer Architecture
- **Hard gates**: Fatal correctness issues cap scores
- **Weighted dimensions**: Quality gradations with explicit weights
- **Validation notes**: What remains unproven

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

### 6. Self-Improving System
- Rubrics can be evaluated using meta-evaluation methodology
- Template versioning with clear upgrade paths
- Feedback loop for continuous improvement

---

## Usage Examples

### Example 1: NIST AI RMF Compliance Evaluation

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
# Generate required outputs: score, breakdown, strengths, weaknesses, next test
```

### Example 2: Base120 Protocol Run Evaluation

```bash
# Select template
cp templates/base120-protocol-run.yaml my-evaluation.yaml

# Customize parameters
# Edit my-evaluation.yaml to set target object, scope, artifact types

# Apply presets
# Add weighting_preset: "analysis_quality"
# Add hard_gate_preset: "advisory"

# Execute evaluation
# Follow rubric to evaluate Base120 protocol run
# Generate required outputs: score, breakdown, strengths, weaknesses, next test
```

---

## Meta-Evaluation

The rubric system itself can be evaluated using the meta-evaluation methodology learned from the Base120 analysis. See `docs/research/meta-evaluation.md` for details on:

- Evaluating rubric quality
- Identifying systematic weaknesses
- Improving rubric design over time
- Creating self-improving evaluation systems

---

## Version History

- **v1.0** (2026-05-28): Initial release with three-layer architecture, HUMMBL-aligned categories, and template library

---

## Contributing

When contributing new templates or improvements:

1. Follow the master template schema in `schema/hummbl-rubric-master.yaml`
2. Validate templates using `tools/template-validator.py`
3. Add examples to `examples/` directory
4. Update version history in `docs/version-history.md`
5. Submit with clear commit message following conventional commits

---

## License

MIT License - See LICENSE file for details

---

## Related HUMMBL Repositories

- **hummbl-io/founder-mode**: Internal ops platform
- **hummbl-io/base120**: Base120 mental models and registry
- **hummbl-io/arcana**: Multi-lens perspective generator
- **HUMMBL/kernel**: Kernel component repository

---

## Contact

For questions or issues related to HUMMBL rubric templates, post to the HUMMBL coordination bus or file an issue in this repository.
