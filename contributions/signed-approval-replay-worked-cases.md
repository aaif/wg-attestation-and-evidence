# Worked Cases for Consumed, Replayed, and Rebound One-Time Approvals

Contributed by Arian Gogani (Latebind), an independent builder. This adds a
domain of worked cases alongside the AMEP suite (PR #1), payment disputes
(PR #2), and local coding-agent enforcement outages (PR #4): what a retained
approval can establish after it has been consumed, replayed, or separated
from the action it was issued for.

**Source and provenance.** All vectors live in
[`arian-gogani/acs687-vectors`](https://github.com/arian-gogani/acs687-vectors)
at commit `ae4425142cae2a218b3cbbc5f8a14b0f36f301d7` (2026-12-23). They follow
the signed-envelope shape of OWASP Agent Control Standard section 10, as
shaped by the discussion in
[`GenAI-Security-Project/agent-control-standard#687`](https://github.com/GenAI-Security-Project/agent-control-standard/issues/687)
with the section 9.3 refusal behavior from PR #294. `MAPPING.md` in the
source repo states what follows the standard's shape exactly and what is
adapted or proposed. Replay runs the repo's own dependency-free verifier:
`python3 -I verify_envelopes.py` (5 vectors checked, 0 failures on
2026-12-23). The vectors are synthetic; no customer data or keys are used.

The source repo is Apache-2.0. The vectors were generated at the prior
commit and the license was added in the pinned commit.

## Row 1: acting-side-only evidence

An approval envelope presented by the acting side can be intact at the
signature layer and still be stale, reused, or no longer tied to the action.
That is the boundary this row makes concrete.

| Vector id | What it pins |
|---|---|
| `3ebc7f6ed60a` | Positive control: fresh one-time approval, same envelope shape, verifies and executes. |
| `c125ea9d9391` | Same one-time approval presented twice in one session. Signature verifies; authorization is consumed; refusal code `REPLAY_CONSUMED (-32009)`. |

## Row 2: observer-preserved evidence

A held record is stronger when the refusing side writes a signed receipt
instead of staying silent. The refusal-receipt vector is proposed as an
addition, not a standard requirement, and is labelled that way.

| Vector id | What it pins |
|---|---|
| `2b32176ccd90` | Refused replay produces its own signed record, hash-linked to the allow that consumed the approval. Evidence, not silence. |
| `3ebc7f6ed60a` | Same shape without a refusal: fresh approval executes. |

## Row 3: both sides and timing boundaries

These two vectors show why binding the approval to one exact action and one
session matters when an outsider checks the record later.

| Vector id | What it pins |
|---|---|
| `d54135723a5e` | Approval issued in an earlier session is replayed in the current one. Refused with `REPLAY_CONSUMED (-32009)`. |
| `78b73b135908` | The action the approval was issued for has since changed (the #51 binding gap). Refused with `REFERENCE_MISMATCH`. |

## Why this set for the table

Each row includes a case where the bytes verify under the spec's section-10
signature check yet the action is refused, plus a positive control of the
same shape. That is the useful distinction for the assurance table: a
signature check shows the envelope is authentic and intact; it does not show
that authority is still live or that the action is still the one approved.
A refused replay is also the clearest test for whether the refusing party
leaves a record at all.

Nothing here proposes a new format or normative change, consistent with the
working group's "guidance, not specifications" boundary. The refusal-as-record
vector is explicitly marked proposed in the source repo.

## Replay

```bash
git clone https://github.com/arian-gogani/acs687-vectors
git -C acs687-vectors checkout ae4425142cae2a218b3cbbc5f8a14b0f36f301d7
python3 -I acs687-vectors/verify_envelopes.py
# expected: 5 vectors checked, 0 failures
```

*Corrections welcome; each vector id is SHA-256 of the canonical input and is
listed in `vectors.json`.*
