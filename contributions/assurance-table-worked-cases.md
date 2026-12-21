# Worked Cases for the Assurance Table Rows

Contributed by Guigui Wang (Correctover), per the commitment recorded on the
working-group proposal thread (Dec 4). This maps representative vectors from
AMEP's pinned test suite onto the assurance-table rows in the proposal
(acting-side-only / observer-preserved / both-sides evidence classes), so each
row can be discussed against a concrete, replayable case instead of an
abstraction.

**Source and provenance.** All vectors cited below live in the AMEP repository
(`stafordtituss/amep`, Apache-2.0 for code/schemas/vectors per LICENSE-CODE; spec text under Community Specification License 1.0), directory `vectors/`, pinned at commit `69fb1a8aa9`
(2026-12-19) so the citations do not move when the suite does (per review
suggestion; the suite adds vectors without renames). Replay runs the suite's
own verifier: `python3 -I amep/verifier/python/amep_verifier.py --check
amep/vectors` (or the TypeScript equivalent
`node amep/verifier/typescript/amep_verifier.mjs amep/vectors`). File names
below are the vectors' own descriptive
names. Our companion cross-verifier corpus (Ed25519 small-order divergence,
11 mainstream implementations, SHA-256 manifest `82d15c0a…`, DOI
10.5281/zenodo.24618874) adds the independent-implementation dimension:
each case can additionally be replayed byte-for-byte across verifiers.

## Row 1 — acting-side-only evidence (self-report with no independent record)

The proposal's core claim for this row: a record produced, retained and
formatted by the acting party alone is self-attestation. AMEP's must-reject
suite pins the failure modes:

| Vector (`vectors/must-reject/`) | What it pins |
|---|---|
| `high-impact-effect-outside-authority--recorded-only-by-the-actor.json` | High-impact effect outside authority, recorded only by the actor — must reject. The actor's own record cannot clean an unauthorized effect. |
| `high-impact-call-reported-not-executed-only-by-the-actor.json` | "Not executed" claimed only by the actor on a high-impact call — must reject; absence of independent record is the failure, not a defense. |
| `write-shared-effect-only-self-reported.json` | Write effect attested only by the acting side — must reject even when everything else is well-formed. |

Positive control (same row, showing what *would* suffice): a second,
structurally identical packet where an independent observer key signs the same
figure is the acceptance boundary — see Row 2.

## Row 2 — observer-preserved evidence (independent record kept by a party that was present)

| Vector | What it pins |
|---|---|
| `vectors/positive/independently-observed-high-impact-effect.json` | High-impact effect with an independent observer record — accept. The observer key is not the actor's and not the host's own operator key. |
| `vectors/positive/high-impact-effect-observed-by-a-key-of-another-operator.json` | Observation signed by another operator's key — accept; the trust boundary is operator separation, not mere multi-signature. |
| `vectors/must-reject/high-impact-effect-observed-only-by-a-key-of-the-host-s-own-operator.json` | Observation signed only by a key of the host's **own operator** — must reject. The host's operator is not an independent party for the host's own actions. |
| `vectors/must-reject/high-impact-effect-outside-authority--recorded-only-by-a-key-of-the-actor-s-own-operator.json` | Symmetric case for the actor's own operator — must reject. |

These two reject-cases are the sharpest material for the assurance table:
they show "more signatures" is not the mechanism — *whose* key holds the
record is.

## Row 3 — both sides / timing boundaries (revocation windows and human handoff)

Revocation timing (the proposal's "checkable later by someone who was not
present" depends on these being unambiguous):

| Vector | What it pins |
|---|---|
| `vectors/must-reject/revoked-between-invocation-and-effect--singletary-case-1.json` | Authority revoked between invocation and effect — must reject. |
| `vectors/positive/revoked-mid-action--inside-the-declared-propagation-window.json` | Mid-action revocation inside the *declared* propagation window — accept, because the window was declared before the fact. |
| `vectors/must-reject/revoked-mid-action--after-the-propagation-window.json` | Same revocation but after the window — must reject. |

Human handoff:

| Vector | What it pins |
|---|---|
| `vectors/positive/risk-budget-exceeded--human-approved.json` | Risk budget exceeded **with** principal confirmation — accept. |
| `vectors/must-reject/principal-confirmation-signed-by-a-host-key.json` | "Principal confirmation" signed by the host's key — must reject. |
| `vectors/must-reject/principal-confirmation-that-does-not-name-the-finding.json` | Confirmation that does not name the finding it approves — must reject. |

## Why this set for the table

The rows differ in one variable only — who can prove the claim — and each row
above has at least one accept and one reject case that differ minimally from
its counterpart, which is what a worked case needs to be useful in charter
discussion. Nothing here is novel format work: it is selection and mapping of
an existing pinned suite, per the WG's "guidance, not specifications" boundary.

## Replay

```bash
git clone https://github.com/stafordtituss/amep
git -C amep checkout 69fb1a8aa9   # commit the citations above are pinned to
python3 -I amep/verifier/python/amep_verifier.py --check amep/vectors
# expected: every vector returns accept/reject with the reason recorded in the vector file
```

Cross-implementation replay against our divergence corpus:

```bash
git clone https://github.com/DSHCorrectover/verifier-divergence-corpus
# vectors.json sha256 82d15c0a0c587f961f41a21bfc1dca3d083a1f2a28d41117e371bfd0f726e52a
```

*Corrections welcome — each citation above can be checked against the file
name it names in the AMEP repository.*
