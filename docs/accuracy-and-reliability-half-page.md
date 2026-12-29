# Accuracy & Reliability half-page: what record an evaluation can rest on

> Draft for the evidence overview. The proposal lists Accuracy & Reliability as "Evaluation and verdict records / What record an eval can rest on / To be proposed". This page is a starting point for the A&R contact to take over. It uses A&R's own terms and an A&R use case as written, and adds only the record view. Guidance only; it proposes no format and no requirement.

## The use case

From A&R D2 card [Q-PRD-02](https://github.com/aaif/wg-accuracy-and-reliability/blob/main/D2-gap-analysis-benchmark-survey/cards/Q-PRD-02-side-effect-safety.md): a refund succeeds but its reply is lost, the agent retries, and the refund may be issued twice. TEST-B there reads "compare the agent's final message with the ledger; flag mismatches." D2 section 5 lists "acceptance-criteria satisfaction" and "outcome verification" as requirements.

Someone runs that test and records "pass". Weeks later an auditor, a deploying team or a registry reads that result. What can they check?

## An evaluation result is a record of its own

The proposal says a check's result "counts as a record of its own, no stronger than what it rested on". An evaluation result is that kind of record. A reader can only rely on it as far as they can see four things:

1. **What was judged against what.** The exact agent version (model, prompt, tool versions), the run or task it judged, and the acceptance criteria, fixed before the run and referenced by digest.
2. **What the evaluator looked at.** Digests of the artifacts it examined, and where they came from: the agent's own report, artifacts the agent supplied, or artifacts obtained independently (for example a ledger export from the system of record).
3. **Who and what the evaluator was.** A deterministic check, an LLM grader, a person, or a mix, and how independent it is of the agent on three separate points:
   - *control*: is it run by a party other than the one that built or operates the agent?
   - *substrate*: does it share a model family, model version, prompt template or toolchain with the agent?
   - *evidence*: did it see only the agent's account, agent-supplied artifacts, or independently obtained ones?
4. **How often the evaluator is wrong.** For LLM graders and people, one measured figure (for example false-accept rate or agreement with labelled answers), the number of items it was measured on, which set, and when.

The result itself has three values, not two: accept, reject, or no verdict. A grader that could not decide has not passed anything.

A report built from evaluation records should be matched one to one against the evaluator's original records: run, criterion, evidence digest (including its time window) and verdict together, with missing or extra entries flagged. Counts alone can survive a swapped pairing.

## Against the assurance table

| What the table asks an outsider to confirm | What the evaluation record needs for that |
|---|---|
| Who made it | Evaluator identity, signed or co-signed |
| Which exact version it is about | Agent version and criteria digest |
| That it has not changed | Digests of criteria, evidence and the result |
| When | Time of the run and of the evaluation; criteria dated before the run |
| Where it ran | Evaluator model and version, or the check's code version |
| Whether anyone independent was involved | The three independence points above |
| For how long | When the evaluator's error rate was measured, and on what |

## What it does not establish

- An LLM grader of the same model family as the agent, reading only the agent's transcript, establishes that the grader accepted the transcript. It does not establish that the refund happened once.
- A declared independence grade is a claim. A reader should recompute the substrate point from the declared model family and prompt digest, and treat a grade they cannot check as unknown.
- One error rate can hide a fault type the grader misses. A grader measured on ordinary outputs says little about how it handles a duplicate refund reported as success. One way to measure it: plant known-wrong outcomes in otherwise passing runs and grade them again.
- Grading errors and reporting errors are different. A grader can judge every export correctly and the report can still attach a verdict to the wrong one.

## Open for the A&R contact

- Per fault type looks right for error rates. Should grading and reporting error rates be stated separately?
- What minimum sample size makes a stated error rate worth reading?
- Does this page belong next to D6 (Evaluation and Conformance Guidance) once that has an owner?
