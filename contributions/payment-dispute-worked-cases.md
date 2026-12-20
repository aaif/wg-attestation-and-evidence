# Worked Cases for Payment and Commerce Disputes

Contributed by Abdellah Ouadoudi (holistis / tokenizen.nl), as an external
project maintainer, not as the named contact for the "Agentic Commerce"
sibling working group (that coordination is still marked "to be proposed" in
the original proposal). This extends the assurance-table worked cases already
contributed in `contributions/assurance-table-worked-cases.md` (AMEP, Correctover)
with a second domain: payment receipts for agentic commerce, where the open
question is "what would each side need to see in a dispute or a refusal."

**Source and provenance.** All vectors cited below are published, versioned,
and license-tagged in their own repositories. Nothing here is a new format or
a normative claim, consistent with the working group's "guidance, not
specifications" boundary: this is selection and mapping of existing, pinned,
replayable vectors onto the same three assurance-table rows used in the AMEP
contribution.

- `holistis/agent-receipt-verify` (Apache-2.0), `vectors/settlement-link/` and
  `vectors/order-dedup/`. Run with `npx -y agent-receipt-verify link-vectors`
  and `npx -y agent-receipt-verify order-dedup`.
- `holistis/pq-receipt-vectors` (MIT), `vectors/receipt-policy-v1.json`. Run
  with `node --test test/*.test.mjs`.

## Row 1: acting-side-only evidence (self-report with no independent record)

A receipt whose own signer set has been quietly reduced is a self-report
trying to look like more than it is.

| Vector (`pq-receipt-vectors/vectors/receipt-policy-v1.json`) | What it pins |
|---|---|
| `reject-pq-half-stripped-from-hybrid-under-classical-policy` | A dual-signed receipt with its post-quantum half stripped, presented as if classical-only was always the policy. Must reject. |
| `reject-classical-half-stripped-from-hybrid-under-pq-policy` | The symmetric case: the classical half stripped from a hybrid receipt under a PQ policy. Must reject. |
| `reject-downgrade-classical-only` / `reject-downgrade-pq-only` | A receipt downgraded to one signature family when the stated policy required both. Must reject. |

In a payment dispute, this is the buyer or seller presenting a receipt that
has been quietly thinned to hide which checks it actually passed.

## Row 2: observer-preserved evidence (independent record kept by a party that was present)

Whether a receipt belongs to a settlement cannot rest on the claimant's own
say-so. It has to open on the on-chain record, and on no other.

| Vector (`agent-receipt-verify/vectors/settlement-link/`) | What it pins |
|---|---|
| `two-identical-payments.json` | Two payments with identical terms (same payer, asset, amount, resource). Each receipt must open on exactly one settlement and no other, even though the two are otherwise indistinguishable. |
| `wrong-nonce-live.json` / `wrong-salt-live.json` | The correct receipt paired with a candidate settlement that belongs to a *different* payment by the same payer. The commitment must not open on it. |
| `two-candidates-ambiguous-live.json` | Two on-chain candidates both look like plausible matches. The honest answer is AMBIGUOUS, not a silent pick. |
| `no-candidates-not-measured.json` | No on-chain read was possible. The honest answer is NOT MEASURED, not a silent accept. |
| `erc8004-step4-payee-check/invalid-payee-mismatch.json` | A record that states a payee differing from the one the referenced settlement actually paid. The real recipient, read from the settlement's own transfer log, decides; the record's own field does not. |

The reject and ambiguous cases are the sharpest material for a dispute: they
show that refusing to guess is itself part of what makes the record checkable
by someone who was not present.

## Row 3: both sides / timing boundaries (same attempt or a new one?)

A dispute over a resent or retried payment hinges on one question: is this
the same attempt, or a new one? The answer depends entirely on which field of
the request a verifier treats as the identity key, a question that came up
live in x402-foundation/x402#2833 (Dec 2026, credited there to viftode4 and
alexar76).

| Vector (`agent-receipt-verify/vectors/order-dedup/`) | What it pins |
|---|---|
| `two-real-orders-identical-payload` | Two genuinely different orders that happen to carry identical-looking payloads. A content-based key collapses them into one; an order-id-based key correctly counts two. |
| `same-authorization-resent` | The same signed authorization resent (for example a client retry). Must count as one attempt, not two. |
| `same-order-resigned-new-nonce` | The same order, re-signed with a new nonce after a failed first attempt. A nonce-based key wrongly counts this as a new order; an order-id-based key correctly counts one. |

For a seller deciding whether to deliver, refuse, or refund, this table is the
difference between double-charging a retrying buyer and letting a buyer
replay the same authorization for a second delivery.

## Why this set for the table

Each row above has at least one accept and one reject (or ambiguous / not
measured) case that differs minimally from its counterpart, the same
property the AMEP contribution used, applied to a different domain. Nothing
here claims the "Agentic Commerce" liaison seat; it is offered as material
that sibling working group's half-page can cite or ignore once it names its
own contact.

## Replay

```bash
git clone https://github.com/holistis/agent-receipt-verify
cd agent-receipt-verify && npm test
npx -y agent-receipt-verify link-vectors
npx -y agent-receipt-verify order-dedup
node vectors/erc8004-step4-payee-check/verify-step4-payee.mjs vectors/erc8004-step4-payee-check/valid-payee-match.json
node vectors/erc8004-step4-payee-check/verify-step4-payee.mjs vectors/erc8004-step4-payee-check/invalid-payee-mismatch.json

git clone https://github.com/holistis/pq-receipt-vectors
cd pq-receipt-vectors && node --test test/*.test.mjs
```

Corrections welcome: each citation above can be checked against the vector
file it names.
