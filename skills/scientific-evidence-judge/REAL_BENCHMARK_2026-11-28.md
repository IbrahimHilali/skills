# SciFact real-data validation of scientific-evidence-judge (2026-11-28)

## Evidence and setup
Official SciFact archive SHA-256: `11c621288d41ac144d29b13b0f8503b3820b7d6e8b1f6ff24dff335c196d76be`.
Source: official SciFact development claims and rationales; 5,183 corpus documents, 300 claims. Evaluation input: 526 prepared tasks, frozen claim-disjoint calibration and held-out splits (seed 20261128). The `proposed_relation` and `split` fields were removed before the conservative lexical judge received each item, to avoid leakage. This is a deterministic, zero-cost heuristic; no paid model or human expert review was performed.

| Metric | Calibration | Held-out |
|---|---:|---:|
| Tasks | 280 | 246 |
| Official positive rationale tasks | 185 | 153 |
| Unreviewed candidate negatives | 95 | 93 |
| Official positives flagged SUPPORTS_CANDIDATE | 0 | 1 |
| Positive candidate coverage | 0.00% | 0.65% |
| Candidate negatives flagged SUPPORTS_CANDIDATE | 0 | 0 |

The heuristic cannot output CONTRADICTS, and does not establish scientific entailment. The observed 0.65% held-out positive candidate coverage is **not** entailment accuracy or benchmark F1. The candidate negatives have no verified labels, so false-acceptance rates cannot be calculated from them. All tasks derive from SciFact development data; claim-disjoint partitions are not external replication.

Existing local reconstructed checkout: `python -m unittest discover -s tests -v` => **43 tests PASS**. This does not include the latest committed new objective-judge tests, which were not present in the local reconstructed checkout.

## Verdict
- Reproducible real-data heuristic evaluation: **COMPLETE**
- Useful semantic scientific judge: **FAIL / NOT DEMONSTRATED**
- Full automated SciFact SUPPORT/CONTRADICT/NEI benchmark: **NOT COMPLETE** (requires a genuine frozen NLI model or authorized local model and official-label evaluation)
- Independently verified human ground truth for proposed negatives: **PENDING**
- Independent replication and scientific certification: **BLOCKED**

Next: run a genuinely semantic NLI judge with frozen model/prompt/decoding; evaluate all supported labels on official gold, compare to majority and lexical baselines, report confusion matrix, precision/recall/F1 and abstention with confidence bounds, and retain held-out isolation.
