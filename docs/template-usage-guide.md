# HUMMBL Rubric Template Usage Guide

This guide explains how to use the HUMMBL rubric template system for consistent evaluation across governance contexts.

## Overview

The HUMMBL rubric template system provides a standardized approach to evaluating governance artifacts, protocol runs, and coordination events. The system uses a three-layer evaluation structure:

1. **Layer 1: Hard Gates** - Binary pass/fail checks that cap maximum possible scores
2. **Layer 2: Weighted Dimensions** - Dimensional scoring with explicit weights (0-100 scale)
3. **Layer 3: Required Outputs** - Standardized evaluation reporting

## Quick Start

### 1. Select a Template

Choose an appropriate template from the `templates/` directory:

- `nist-ai-rmf-compliance.yaml` - NIST AI RMF compliance evaluations
- `base120-protocol-run.yaml` - Base120 mental model protocol evaluations
- `agent-coordination.yaml` - Multi-agent coordination evaluations

### 2. Configure Parameters

Review and customize the template parameters:

```yaml
parameters:
  context_name: "your_context_name"
  framework_reference: "framework_version"
  evaluation_scope: "single_document"  # or multi_phase, fleet_wide, cross_repo
  artifact_types: ["ADR", "policy", "evidence_pack"]
  governance_level: "individual"  # or team, fleet, external
  stakeholder_type: "operator"  # or maintainer, auditor, regulator
  risk_profile: "medium"  # or low, high, critical
  compliance_criticality: "recommended"  # or informational, required, mandatory
```

### 3. Apply Presets (Optional)

Apply weighting and hard gate presets from the `presets/` directory:

**Weighting Presets:**
- `weighting-governance-compliance.yaml` - High-stakes compliance emphasis
- `weighting-risk-assessment.yaml` - Risk-focused emphasis
- `weighting-agent-coordination.yaml` - Fleet operations emphasis

**Hard Gate Presets:**
- `hard-gate-strict-compliance.yaml` - Zero tolerance for failures
- `hard-gate-advisory.yaml` - Moderate tolerance for failures
- `hard-gate-experimental.yaml` - Minimal tolerance for failures

### 4. Execute Evaluation

Follow the three-layer evaluation process:

#### Layer 1: Hard Gate Assessment

For each hard gate:
1. Check if the fail condition is met
2. If failed, apply the max score cap
3. Document the gate status

#### Layer 2: Weighted Dimension Assessment

For each weighted dimension:
1. Review the scoring anchors
2. Assign a score based on behavioral evidence
3. Calculate weighted score: `(score / max_score) * weight`
4. Document specific evidence for the score

#### Layer 3: Required Outputs

Compile the required final outputs:
- Numeric score (0-100)
- Hard gate status
- Weighted breakdown
- Top 3 strengths
- Top 3 weaknesses
- Score caps triggered
- Next validation test
- Limitations

### 5. Document Results

Create an evaluation report following the example format in `examples/base120-evaluation-example.md`.

## Template Structure

### Master Schema

The master schema (`schema/hummbl-rubric-master.yaml`) defines the canonical structure for all templates:

- **Parameters**: Context-specific configuration
- **Hard Gates**: Binary pass/fail checks with score caps
- **Weighted Dimensions**: Dimensional scoring with explicit weights
- **Required Outputs**: Standardized evaluation reporting
- **Usage Notes**: Template-specific guidance

### Template Components

#### Parameters

Parameters define the evaluation context:

- `context_name`: Name of the evaluation context
- `framework_reference`: Framework being evaluated against
- `evaluation_scope`: Scope of the evaluation
- `artifact_types`: Types of artifacts being evaluated
- `governance_level`: Governance level of the evaluation
- `stakeholder_type`: Primary stakeholder type
- `risk_profile`: Risk profile of the evaluation context
- `compliance_criticality`: Compliance criticality level

#### Hard Gates

Hard gates are binary pass/fail checks:

- `fail_condition`: Condition that triggers the gate
- `max_score_if_failed`: Maximum possible score if gate fails
- `severity`: Severity level (critical, high, medium, low)

#### Weighted Dimensions

Weighted dimensions provide dimensional scoring:

- `weight`: Weight in total score (0-100)
- `description`: What the dimension measures
- `scoring_anchors`: Behavioral definitions for score ranges

#### Required Outputs

Required outputs ensure consistent reporting:

- `numeric_score`: Final evaluation score (0-100)
- `hard_gate_status`: Pass/fail status with triggered gates
- `weighted_breakdown`: Dimension-by-dimension scores
- `top_3_strengths`: Top 3 strengths with evidence
- `top_3_weaknesses`: Top 3 weaknesses with evidence
- `score_caps_triggered`: List of failed hard gates
- `next_validation_test`: Concrete downstream test requirement
- `limitations`: Aspects requiring further validation

## Best Practices

### Evaluation Process

1. **Review the artifact** before applying the template
2. **Customize parameters** to match the evaluation context
3. **Apply appropriate presets** for weighting and hard gates
4. **Execute hard gate assessment** first to identify fatal issues
5. **Score weighted dimensions** with specific evidence for each score
6. **Compile required outputs** following the standard format
7. **Document improvement recommendations** based on findings

### Scoring Guidelines

- **Use scoring anchors** as behavioral definitions, not arbitrary ranges
- **Provide specific evidence** for each score, not general statements
- **Be consistent** in scoring across similar dimensions
- **Document rationale** for outlier scores
- **Consider context** when applying scoring anchors

### Evidence Documentation

- **Cite specific artifacts** when providing evidence
- **Quote relevant sections** to support scoring decisions
- **Link evidence to dimensions** explicitly
- **Document missing evidence** as weaknesses
- **Include source references** for traceability

### Quality Assurance

- **Review hard gate logic** before applying to ensure appropriate severity
- **Validate weight sums** to ensure they total 100
- **Check scoring anchor consistency** across dimensions
- **Verify required outputs completeness** before finalizing
- **Peer review evaluations** for high-stakes contexts

## Common Use Cases

### Governance Compliance

Use the NIST AI RMF Compliance template with:
- `weighting-governance-compliance.yaml` preset
- `hard-gate-strict-compliance.yaml` preset
- Fleet-level governance
- Auditor stakeholder perspective

### Protocol Evaluation

Use the Base120 Protocol Run template with:
- Default weighting (no preset needed)
- `hard-gate-advisory.yaml` preset
- Individual-level governance
- Operator stakeholder perspective

### Fleet Operations

Use the Agent Coordination template with:
- `weighting-agent-coordination.yaml` preset
- `hard-gate-strict-compliance.yaml` preset
- Fleet-level governance
- Operator stakeholder perspective

### Risk Assessment

Use any template with:
- `weighting-risk-assessment.yaml` preset
- `hard-gate-advisory.yaml` preset
- Team-level governance
- Maintainer stakeholder perspective

## Troubleshooting

### Template Not Applying Correctly

1. Verify template version compatibility
2. Check parameter configuration
3. Validate YAML syntax
4. Review master schema for structural requirements

### Scoring Inconsistency

1. Review scoring anchors for clarity
2. Provide more specific evidence
3. Calibrate scoring across evaluators
4. Document scoring rationale explicitly

### Hard Gate Failures

1. Review fail condition logic
2. Verify severity classification
3. Consider context for gate applicability
4. Document gate failure rationale

## Advanced Usage

### Custom Templates

Create custom templates by:

1. Copy the master schema structure
2. Customize parameters for your context
3. Define context-specific hard gates
4. Configure weighted dimensions with appropriate anchors
5. Set required outputs for your reporting needs
6. Add usage notes for template guidance

### Custom Presets

Create custom presets by:

1. Review existing preset structure
2. Adjust weights based on context priorities
3. Modify hard gate severity and caps
4. Document rationale for preset configuration
5. Add usage context and alternatives

### Template Validation

Validate templates by:

1. Checking YAML syntax
2. Verifying weight sums total 100
3. Validating scoring anchor completeness
4. Testing hard gate logic
5. Reviewing required outputs coverage

## Resources

- **Master Schema**: `schema/hummbl-rubric-master.yaml`
- **Templates**: `templates/` directory
- **Presets**: `presets/` directory
- **Examples**: `examples/` directory
- **Repository README**: `README.md`

## Support

For questions or issues:

1. Review this usage guide
2. Check example evaluations
3. Review template usage notes
4. Consult repository documentation
5. Contact governance team for complex cases
