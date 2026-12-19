# Mathematical Discovery Appraisal — Experimental rubric v0.1

**Warning:** These labels are provisional subjective research annotations, not calibrated probabilities, bibliometric grades, or official mathematical rankings.

## Independent dimensions

1. Logical coherence and proof status (gate, not a rarity bonus)
2. Novelty relative to documented prior art
3. Nontriviality and conceptual depth
4. Generality
5. Generative power (new nontrivial consequences)
6. Explanatory and unifying power
7. Demonstrated capability gains over controlled baselines
8. Mathematical or external usefulness

Record evidence and unknowns for each dimension. Do not simply sum numerical scores. A false theorem or unsupported novelty claim cannot be compensated by high apparent usefulness.

## Provisional rarity

| Label | Working interpretation |
| --- | --- |
| N | Known rediscovery or trivial construction |
| R | Limited novelty or nontrivial contribution |
| SR | Credibly novel, substantive mathematical content |
| SSR | Potentially important problem solution, generalization, or broad implications |
| UR | Potentially powerful new theory or method spanning several problem areas |
| LR | Hypothesized field-transforming contribution; extraordinary evidence required |
| Unrated | Insufficient evidence for meaningful classification |

Append **candidate** when proof or literature checks remain open. The taxonomy does not assert measured discovery frequencies. Avoid LR claims without extraordinary independent evidence.

## Required appraisal card

```yaml
result_id: MTG-EXAMPLE-001
result_type: theory
rarity: Unrated
rarity_status: provisional
confidence: uncalibrated
proof_status: not_checked
prior_art_status: not_checked
verified_evidence: []
uncertainties: []
potential_upgrades: []
potential_downgrades: []
reviewer: self_assessment
rubric_version: '0.1'
```

## New-theory assessment

Check: (a) consistent/nonvacuous model examples; (b) reduction or equivalence to existing frameworks; (c) nontrivial consequences; (d) held-out tasks where the theory changes what can be proved, computed, or explained. Use matched baselines and distinguish demonstrated from speculative benefits.

## Reappraisal and calibration

Never overwrite the initial appraisal. Record dated revisions, reasons, sources, evaluator identity, and rubric version. Evaluate predictive quality using historical time-sliced blind tests, independent reviewers, held-out examples, and negative findings. Future impact cannot be reliably inferred from a single model's confidence.