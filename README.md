# Mathematical Theory Genesis (MTG)

**An open experimental protocol for AI-assisted mathematical theory generation, critical evaluation, and reproducible research.**

Author: Tae Coshida · Version: R2 / 0.1.0 · 2026-12-19

> Experimental research protocol. It does not establish that a generated theorem is correct, novel, or important. AI self-assessments are not independent verification.

## Quick start

1. Copy [`PROMPT.md`](PROMPT.md) into an AI assistant (or [`PROMPT.ja.md`](PROMPT.ja.md) for Japanese).
2. Execute a research cycle: definitions, examples, counterexample attempts, and an appraisal card.
3. Independently check claims with reviewers, literature searches, and formal proof where feasible.
4. Preserve claims, revisions, evidence, and review status.

## Files

- [English prompt](PROMPT.md)
- [日本語プロンプト](PROMPT.ja.md)
- [Experimental appraisal rubric](APPRAISAL.md)
- [Contributing guidelines](CONTRIBUTING.md)
- [MIT license](LICENSE)

## Scope and limitations

MTG invites models to invent mathematical structures, derive consequences, test conjectures, compare prior art, and record provisional assessments. It is **not** a validated novelty detector, proof checker, or objective measure of mathematical significance. Rarity labels are experimental annotations, not academic rankings.

## Evaluation

Compare MTG against baseline prompts using matched models, tools, time and compute on held-out tasks, with blinded independent reviewers. Separately report mathematical validity, novelty, usefulness, cost, uncertainty, and negative results.

## Attribution

Protocol authored by Tae Coshida with AI assistance. Cite this repository and the specific commit or release used. AI-assisted drafting does not imply independent mathematical validation.

## License

MIT; see [LICENSE](LICENSE).