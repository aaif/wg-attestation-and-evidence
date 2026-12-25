# Agentic commerce half-page — what each side needs to see in a refusal or a dispute

> Second of the three Dec-4 contributions (WG proposal #6 thread, comment id
> 7426365261): drafted from the AP2 fixtures crosswalk
> ([google-agentic-commerce/AP2#402](https://github.com/google-agentic-commerce/AP2/issues/402)),
> with the **verifier-side columns filled** and the AMEP side left **open** for
> the AMEP maintainers to complete, as agreed. Selection and mapping only; no
> new format, no normative claims. Individual submissions at the IETF layer;
> not an RFC or IETF endorsement.

The crosswalk judgment this page rests on was produced on 2026-11-25 and is
public with per-input sha256 locks: `ccs-column.json` (format `ccs-column/1.0`,
inputs fetched from `stafordtituss/amep packages/conformance/test/fixtures/ap2/`),
joined with the threeway pin bundle. Verifier divergence corpus pinned at
`2704e43004fc` (vectors.json sha256 `82d15c0a…f726e52a`), DOI
10.5281/zenodo.24618874, vector lock `0c517462`.

## Refusal at dispatch (before any funds move)

| Side | What that side needs to see |
|---|---|
| Issuer / merchant (AP2 mandate side) | The exact mandate terms the verifier judged against (amount, currency, recipient, constraints), and which constraint the request failed — from the mandate object, not from the verifier's own summary. |
| **Verifier (filled)** | (a) the **probe verdict** — what the check actually measured (signature, disclosure digests, kb sd_hash, receipt.reference join, conditional checkout bindings, cumulative constraints — recomputed, not trusted); (b) the **named cause** from a closed vocabulary for everything the state cannot say — a refusal without a cause is not a verdict; (c) the **caller-anchor state** — pinned to which trust anchor, or unpinned (conditional result); (d) the **manifest lock** naming the inputs the judgment rests on. |
| Relying party (AMEP side) | **OPEN** — to be filled by the AMEP side per the Dec-4 split. |

## Refusal after settlement attempt (response lost, claim recovered, attempt duplicated)

| Side | What that side needs to see |
|---|---|
| Issuer / merchant (AP2 mandate side) | Whether the mandate was consumed (settlement evidence), and the binding between the settlement record and the approved mandate — settlement is a distinct event from delivery. |
| **Verifier (filled)** | Same four items as dispatch refusal, plus: the verdict must name **which historical inputs** it rests on — a decision may rest only on named, pinned inputs, and missing or unreachable history is its own outcome (never a newest-by-default answer; cf. the whole-history boundary settled on public-agent-conformance, Dec 25). |
| Relying party (AMEP side) | **OPEN** — to be filled by the AMEP side per the Dec-4 split. |

## Dispute after settlement (was this payment authorized, and by whom)

| Side | What that side needs to see |
|---|---|
| Issuer / merchant (AP2 mandate side) | The approval chain (who approved, under which mandate version) and the settlement record it produced. |
| **Verifier (filled)** | An **independently re-runnable determination**: fixed vectors + expected results declared before the run + idempotent replay (the replay record is the first ledger row), so a third party can re-derive the conclusion without trusting either party. A signature being valid does not make the action legitimate — the check separates cryptographic validity from authorization. |
| Relying party (AMEP side) | **OPEN** — to be filled by the AMEP side per the Dec-4 split. |

## Standing terms for the AMEP side

- The three open cells are yours to complete; the split from Dec 4 stands
  (assurance cases delivered; listing entry waits on adopter criteria; this
  half-page = verifier side filled, AMEP side open).
- Anything you deliver becomes a corpus vector under the standing delivery
  terms: [VECTOR-INTAKE.md](https://github.com/DSHCorrectover/ccs-conformance-vectors/blob/main/VECTOR-INTAKE.md)
  — one record per file, expected verdicts declared twice, per-file sha256,
  hash lock, attribution to the delivering party, zero payment in either
  direction.
- Pin the AMEP suite version when you fill the cells, so the result record can
  name both ends.

*Verifier-side columns contributed by Guigui Wang (Correctover) — individual
submission; not an RFC, IETF or W3C endorsement. Vocabulary: probe verdict /
gap cause / caller-anchor per draft-correctover-ccs rev12 §1.9 (individual
submission).*
