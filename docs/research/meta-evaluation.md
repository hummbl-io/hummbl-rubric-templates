# Meta-Evaluation Methodology

Evaluating the rubric system itself — rubric quality, systematic weaknesses, and self-improvement.

## Purpose

The rubric templates in this repository evaluate artifacts (compliance assessments, governance processes, agent outputs). Meta-evaluation applies the same evaluative discipline to the rubrics themselves, closing the loop: rubrics that cannot be evaluated cannot be improved, and rubrics that are never evaluated drift from their intended purpose.

## Evaluating Rubric Quality

A rubric is high-quality when:

1. **Discriminative power** — the rubric separates strong artifacts from weak ones. If every artifact scores the same, the rubric has no signal. Test with a diverse artifact set and check score variance.

2. **Calibration** — scores correlate with independent expert judgment. If the rubric scores an artifact at 90/100 but expert review rates it poorly, the rubric is miscalibrated. Periodically cross-check against expert review.

3. **Coverage** — the dimensions capture the aspects that matter for the evaluation context. Missing dimensions produce blind spots; redundant dimensions inflate scores without adding signal.

4. **Weight balance** — dimension weights reflect actual importance, not historical accident. A dimension weighted at 15% that never changes the outcome is over-weighted; one weighted at 5% that determines pass/fail is under-weighted.

5. **Hard gate correctness** — hard gates fire on the right conditions. A hard gate that never fires is dead code; one that fires too often blocks legitimate work. Audit hard gate trigger rates.

## Identifying Systematic Weaknesses

Run the rubric against a corpus of artifacts and look for:

- **Score clustering** — if 80% of artifacts score between 70-80, the rubric lacks discriminative power in that range.
- **Dimension correlation** — if two dimensions always score the same, they are measuring the same thing. Merge or differentiate.
- **Hard gate bypass** — if artifacts that should fail a hard gate pass anyway, the gate condition is too narrow.
- **Weight insignificance** — if removing a dimension's weight contribution does not change the pass/fail outcome for any artifact in the corpus, the dimension is decorative.
- **Anchor drift** — if scoring anchors are interpreted differently over time (the same artifact scores differently months apart), the anchors need tighter language.

## Improving Rubric Design Over Time

1. **Log evaluation outcomes** — record every evaluation result with artifact reference, scores per dimension, hard gate triggers, and evaluator notes.
2. **Periodic re-review** — every N evaluations (or quarterly), review the log for patterns. Are some dimensions always high? Always low? Never triggered?
3. **Adjust weights** — re-weight dimensions based on observed discriminative power. Dimensions that never vary get lower weight; dimensions that drive outcomes get higher weight.
4. **Refine anchors** — tighten anchor language when inter-evaluator disagreement is high for a dimension.
5. **Add or remove dimensions** — if a systematic weakness is identified (e.g., all rubrics ignore accessibility), add a dimension. If a dimension is redundant, remove it.
6. **Version the rubric** — every change increments the rubric version. Old evaluations reference their rubric version for traceability.

## Creating Self-Improving Evaluation Systems

A self-improving rubric system has three components:

1. **Evaluation** — the rubric scores an artifact.
2. **Meta-evaluation** — the rubric's own performance is scored (using this methodology).
3. **Feedback loop** — meta-evaluation results drive rubric changes, which are versioned and deployed.

The loop is closed when rubric improvements produce measurably better discriminative power, calibration, or coverage in the next evaluation cycle. If improvements do not produce measurable change, the meta-evaluation itself needs revision.

## Related

- `schema/` — master template schema defining dimension structure and hard gate semantics
- `templates/` — context-specific evaluation templates
- `presets/` — weighting and hard gate configurations
- `examples/` — example evaluations with scores (use for calibration checks)
