# Examples Directory

This directory contains example evaluations demonstrating how to use the HUMMBL rubric template system.

## Example Files

### Base120 Protocol Run Evaluation
- **File**: `base120-evaluation-example.md`
- **Template**: `templates/base120-protocol-run.yaml`
- **Context**: Base120 mental model protocol run evaluation
- **Score**: 85/100
- **Purpose**: Demonstrates complete three-layer evaluation with hard gates, weighted dimensions, and required outputs

## Example Structure

Each example evaluation follows the standard three-layer structure:

### Layer 1: Hard Gate Assessment
- Binary pass/fail for each hard gate
- Score cap specification for failed gates
- Severity classification for each gate
- Overall hard gate status

### Layer 2: Weighted Dimension Assessment
- Dimension-by-dimension scoring
- Weighted score calculation
- Evidence for each score
- Total weighted score

### Layer 3: Required Final Outputs
- Numeric score (0-100)
- Hard gate status
- Weighted breakdown
- Top 3 strengths
- Top 3 weaknesses
- Score caps triggered
- Next validation test
- Limitations

## Using Examples

1. **Review the example** to understand the evaluation structure
2. **Adapt the template** to your specific context
3. **Apply the evaluation** using the same three-layer process
4. **Document results** following the example format

## Creating New Examples

When creating new examples:

1. Use the appropriate template from `templates/`
2. Apply relevant presets from `presets/` if needed
3. Follow the three-layer structure demonstrated in examples
4. Include specific evidence for each score
5. Document improvement recommendations
6. Add evaluation metadata

## Example Metadata

Each example should include:

- Template version used
- Evaluation date
- Evaluator identity
- Review status
- Next review date
- Validation status

## Contributing Examples

To contribute new examples:

1. Create a new markdown file in this directory
2. Follow the naming convention: `{context}-evaluation-example.md`
3. Use the standard three-layer structure
4. Include comprehensive evidence and rationale
5. Add to this README with a brief description
