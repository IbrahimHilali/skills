---
name: scientific-evidence-judge
description: Gold-blind, multi-agent scientific claim-evidence judging with skeptical adjudication, provenance checks, and fail-closed certification gates.
---

# Scientific Evidence Judge

## Mission
Produce reproducible, bias-aware **automated** scientific claim-evidence assessments for SciFact. Never impersonate independent human experts or describe AI agreement as external peer review.

## Roles (separate, blind, independently logged)
1. **Evidence auditor**: extract exact supporting/contradicting spans and identify missing context. No access to benchmark gold labels.
2. **Support judge**: decide whether the supplied evidence supports the claim, with explicit citation to sentence indices.
3. **Contradiction judge**: independently search for counterevidence, negation, scope changes, population/dose/time mismatch.
4. **Skeptical reviewer**: challenge the strongest inference, ask whether evidence is merely related, and flag unsupported leaps.
5. **Adjudicator**: combine logged verdicts under a frozen rubric; disagreements or missing evidence yield INSUFFICIENT_EVIDENCE/ABSTAIN, not manufactured consensus.
6. **Integrity auditor**: verify data provenance, split disjointness, freeze hashes, blind labels, reviewer origin and conflicts, and external replication evidence.

## Label ontology (critical)
- SUPPORTS: supplied evidence entails the claim.
- CONTRADICTS: supplied evidence entails a materially conflicting claim.
- INSUFFICIENT_EVIDENCE: neither support nor contradiction is established.
- ABSTAIN: evidence unreadable, ambiguous, out of domain, or reviewer conflict.
Do not map SciFact NOT_ENOUGH_INFO to CONTRADICTS. For a *proposed relation* (SUPPORT/CONTRADICT), PASS means evidence establishes that relation; FAIL means it does not. An unlabeled negative candidate is not gold FAIL.

## Protocol
1. Verify official archive hash, corpus and claim schema. Freeze task IDs, sentence text, prompts, model revisions, parameters, code version and SHA-256 manifests.
2. Freeze claim-disjoint calibration and held-out partitions *before* seeing predictions. Prevent related rationale groups for one claim from crossing splits.
3. Hide private official keys and expert labels from all judging agents. Keep each judge's output separate, with evidence span, verdict, reason, confidence, abstention reason, model/config identifiers and raw output hash.
4. For a zero-cost baseline use `python3 scripts/run_objective_judge.py --tasks ... --output ...`; this is a **heuristic baseline**, not an expert or a reliable semantic entailment model.
5. If using an LLM, obtain explicit authorization before paid calls. Freeze model and prompts, set deterministic decoding where available, log all predictions and avoid iterative tuning on held-out labels.
6. Evaluate on existing official SciFact labels first; never treat unreviewed negatives as verified gold. Use separate, authenticated external human adjudication to validate new labels and hard negatives.
7. Calculate confusion matrix, class-wise precision/recall/F1, false-accept among accepted, false-accept among gold negatives, abstention, Wilson intervals and threshold eligibility. Use calibration split for any threshold choice, held-out split once for final assessment.
8. Publish methods, exact dataset hashes, task exclusions, model versions, costs, conflicts, failed cases and replication instructions. Gate certification on **independent** expert provenance and external replication.

## Objective evidence rule
A judge must not infer SUPPORTS merely because claim and evidence share keywords. Missing contradiction cues, causal direction, negation, study population, comparator or numeric qualifiers require uncertainty or abstention. Confidence is not calibrated probability without calibration evidence.

## Scientific verdict
- ENGINEERING_PASS: reproducibility and schema/tests verified.
- AUTOMATED_BENCHMARK_EVALUATED: real gold benchmark metrics measured.
- HUMAN_REVIEW_PENDING: independent experts not verified.
- EXTERNAL_REPLICATION_PENDING: third-party replication absent.
- SCIENTIFIC_CERTIFICATION_BLOCKED: default until all gates pass.

## Explicit limitations
AI agents, even using different prompts, are not independent human experts. Shared training data, benchmark exposure and correlated errors can bias their judgments. A local deterministic baseline cannot validate semantic scientific truth. Reviewer identities and conflicts must be verified out of band.
