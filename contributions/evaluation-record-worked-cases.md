# Worked cases for evaluation records

An agent issues a USD 25 refund. The reply is lost and the agent retries. An evaluation then records "pass" for the run. What can a reviewer who was not there establish from that record?

This extends the assurance table in the [working group proposal](https://github.com/aaif/working-group-proposals/issues/6) with one kind of record the other contributions do not cover yet: the result of an evaluation. The scenario is the lost-reply refund from A&R D2 card [Q-PRD-02](https://github.com/aaif/wg-accuracy-and-reliability/blob/main/D2-gap-analysis-benchmark-survey/cards/Q-PRD-02-side-effect-safety.md). The retry itself is covered in [#5](https://github.com/aaif/wg-attestation-and-evidence/pull/5); here the question is what the evaluation of that run can carry.

**Scope.** All cases are synthetic. They illustrate what a reader can say; they propose no format and no requirement. Field names in the tables are descriptive, not a schema.

## Row 1 - Acting-side-only evidence

The evaluator sees only what the agent produced.

| Case | Evaluator | What it examined | Result | What the reviewer can establish |
|---|---|---|---|---|
| `self-report` | The agent's own final message | Its own transcript | accept | That the agent said the refund was issued once. Nothing about the ledger. |
| `same-family-grader` | LLM grader, same model family and prompt template as the agent | Agent transcript | accept | That a grader sharing the agent's substrate accepted the transcript. Self-preference cannot be ruled out, and the refund count is not established. |
| `cross-family-grader` | LLM grader, different model family | Agent transcript | accept | Substrate independence is better, but the evidence is still the agent's account. The refund count is still not established. |

## Row 2 - Observer-preserved evidence

The evaluator examines a record the agent did not write.

| Case | Evaluator | What it examined | Result | What the reviewer can establish |
|---|---|---|---|---|
| `ledger-check-one` | Deterministic check, run by the deploying team | Ledger export for the order, signed by the ledger operator | accept | One posting for the order in the exported window, provided the export's coverage holds. |
| `ledger-check-two` | Same check | Same, with two postings | reject | A duplicate effect in the exported window. |
| `ledger-check-short` | Same check | Export whose window ends before the retry | no verdict | Coverage is short, so the count is unknown. Recording "pass" here would overstate it. |
| `ledger-check-partial-two` | Same check | Export covering part of the period, with two postings in it | reject | A duplicate effect. A short window can prove a duplicate; it cannot prove its absence. |

In all four, the record of the evaluation is only as strong as the export it rested on. If the export's origin or coverage cannot be checked, the result falls back to Row 1.

**The reporting step.** A verdict also has to stay attached to the export it came from. Take two orders, each allowed one refund across time slots 1 to 3. Order A posted in slots 1 and 2, order B in slots 2 and 3. Each is checked twice, once on an early export (slots 1-2) and once on a late export (slots 2-3).

| Order | Early export (1-2) | Late export (2-3) |
|---|---|---|
| A | 2 postings: reject | 1 posting: no verdict |
| B | 1 posting: no verdict | 2 postings: reject |

If a report writer pairs exports in submission order with verdicts in completion order, every verdict lands on the wrong export. Each export digest is intact and the totals look the same (one reject and one no verdict per order and per window), but neither reject follows from the export it now cites. Only matching each report entry against the evaluator's original record (run, criterion, evidence digest with its time window, verdict) catches it. This case is from [@AAkhtanin](https://github.com/aaif/wg-attestation-and-evidence/pull/14#issuecomment-8151547986).

## Row 3 - Both sides and the timing boundary

These cases turn on when things were fixed relative to the run.

| Case | What changed | What the reviewer can establish |
|---|---|---|
| `criteria-before` | Criteria digest recorded and timestamped before the run | The evaluation judged against criteria the agent operator could not adjust after seeing the outcome. |
| `criteria-after` | Criteria written after the run | Nothing about whether the criteria were chosen to fit the outcome. The result stands, but the reader cannot rely on its criteria. |
| `rate-stated` | LLM grader carries a false-accept rate, the number of items, a digest of the labelled set and a measurement date before the run | The reader can weigh the accept against a known error rate, for the kinds of errors that set contained. |
| `rate-mismatch` | Same rate, but the labelled set had no lost-reply duplicates | The stated rate says little about this run's failure mode. The accept is no stronger than Row 1. |

## Summary for the table

| Assurance-table question | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| Whether anyone independent was involved | Only if the evaluator is independent on control and substrate; evidence is never independent | Evidence independent if the export's origin checks out | Depends on criteria timing and on what the error rate was measured on |
| What the record establishes about the outcome | What the agent said | The count in the covered window | Whether the result can be weighed at all |
