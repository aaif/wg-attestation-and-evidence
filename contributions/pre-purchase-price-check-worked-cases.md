# Worked Cases for a Retained Pre-Purchase Price Check

An agent receives a quote of USD 0.06 per lookup. The buyer supplies a rate of
USD 0.04 per lookup. A comparison records a mismatch. A reviewer later asks,
**“Was the quote two cents above the agreed rate?”**

There are two questions inside that one. Can the reviewer reproduce the
comparison? Can the reviewer establish that the supplied rate was the agreed
rate at the time of the offer?

This is the price-check case listed in the [working group proposal](https://github.com/aaif/working-group-proposals/issues/6)
and raised in [#11](https://github.com/aaif/wg-attestation-and-evidence/issues/11).

**Source and scope.** Contributed by TKCollective (JK). Disclosure: I
am the founder of Tanilo, which publishes the comparison rule used in the
Replay section. I contribute here as an individual. The example is synthetic.
It assumes one applicable term in the supplied inputs, with matching seller,
service, currency and unit. The quoted amount is a unit price. No purchase or
payment is assumed.

## Row 1 — Acting-side-only evidence

The buyer runs the check and retains a signed result. The result includes
hashes of the offer and the supplied terms. The reviewer has a verification
key. A valid signature ties the result to that key. Identifying the signer
also requires a trustworthy link between the key and the signer.

Every input to the check came from the buyer. That holds whether the buyer's
own tool or a separate checking service signed the result. A buyer without the separate
signer's key cannot alter the signed result without detection. The signature
does not show that the quote came from the seller or that the supplied rate
was agreed.

Consider three ways the buyer might retain the same check.

| Records available to the reviewer | What the reviewer can establish |
| --- | --- |
| A. Signed result and verification key | The signed result reports a mismatch. Any figures it records are the signer's statement of what was compared. The reviewer can check its integrity. |
| B. A plus the exact offer, the complete supplied terms and the pinned comparison rule | Check both input hashes against the signed result, then replay the rule. The recorded offer exceeds the supplied rate by USD 0.02 per lookup. |
| C. A plus the offer, with the supplied terms no longer available | The reviewer can check the offer hash and read the conclusion. Without the terms, the reviewer cannot repeat the selection of the applicable rate. |

In C the original comparison reached a result. Losing the terms later does
not turn that result into an indeterminate finding. A reviewer who runs the
rule on the offer with an empty terms array (`terms: []`) gets a new result,
“no applicable term”, with a terms hash that differs from the signed one.
That result describes the reviewer's inputs. It is not a replay of the buyer's check. For comparison,
if two applicable terms had remained unresolved at check time, a reviewer
with all the inputs would reproduce that same unresolved result.

## Row 2 — Observer-preserved evidence of the offer

Suppose the seller independently retained the quote it issued. The reviewer
can authenticate that record and link it to this offer, for example by a
shared quote identifier and matching offer details. The seller's record then
corroborates that the quote was issued, its price and its time. The seller is
a counterparty and not a neutral witness. It is a separate operator, and the
buyer does not control its record.

For this example, the buyer runs the check locally and no independent party
observes it. The seller's record says nothing about whether the buyer ran
the comparison, when, or on which terms.
For that question this row is empty.

## Row 3 — Both sides and the timing boundary

Start with B and add an agreement the reviewer can authenticate without
relying on the buyer, for example a copy signed by both parties. This is the
fourth retention scenario in #11. Check which agreement version covered the
seller, service, quantity and unit at the offer time, including any
amendments. If the offer time comes only from the buyer, the conclusion
remains conditional on that time. The agreement alone does not show that
anyone observed this quote or the buyer's check.

Now add the seller's matching quote record from Row 2. Assume it corroborates
the USD 0.06 price and the time of the offer. Keep the buyer's record fixed
and vary only what the authenticated agreement establishes.

| What the authenticated agreement establishes | Replay of the buyer's check | What the reviewer can conclude |
| --- | --- | --- |
| USD 0.04 per lookup applied | Mismatch | The quote was USD 0.02 above the agreed rate. |
| USD 0.06 per lookup applied | The same mismatch | The quote matched the agreement. The supplied rate was not the agreed rate for this offer. |
| Two versions in effect with different rates and no established precedence | The same mismatch | The agreed rate is unresolved. The claim stays open. |

In all three cases the reviewer reproduces the buyer's result exactly. Only
the first supports the claim that the seller quoted above the agreed rate.
The records do not say why the supplied rate differed in the second.

None of the cases establishes that the buyer authorized a purchase, acted on
the check, or paid. Establishing that the check preceded a particular
purchase would also require records linking and ordering those events. The
same limits apply when the comparison records a match.

## Why this set for the table

The three Row 3 cases differ in one variable only: what the authenticated
agreement establishes. The buyer's signed result, its inputs and its replay
are identical in all three. That isolates the point where reproducing a check
stops and independent corroboration of its inputs begins. Row 1's A, B and C
do the same for retention: one check, three sets of retained records.

This is one documentation example. It proposes no result names and no
requirements.

## Replay

The comparison rule is public and pinned at commit `4401b60` of
`TKCollective/tanilo-receipt-spec`, folder `checks/contract-price-match`
(code Apache-2.0, vectors CC0-1.0). It needs Node and nothing else.

```bash
git clone https://github.com/TKCollective/tanilo-receipt-spec
cd tanilo-receipt-spec
git checkout 4401b6094c69e33fa4dd3476edd77bfeae17f832
cd checks/contract-price-match
node contract-price.test.mjs
# expected last line: 97 cases, 618 assertions passed, 0 failed
```

Published vectors for the distinctions above: `cpm-002` (mismatch), `cpm-031`
(two versions in effect, no declared precedence) and `cpm-055` (no terms
supplied).

To reproduce this example's own figures, save the following as `example.mjs`
in that folder and run `node example.mjs`.

```js
import { evaluateContractPrice } from "./contract-price.js";

const offer = { unit_price: "0.06", currency: "USD", unit: "lookup", quantity: "1",
  seller: "seller.example", sku: "lookup.v1", offered_at: "2026-12-01T12:00:00Z" };
const term = (price, version = "1") => ({ agreement_id: "EXAMPLE-1", version,
  seller: "seller.example", product_scope: { skus: ["lookup.v1"] }, currency: "USD",
  unit: "lookup", price_per_unit: price, effective_from: "2026-01-01T00:00:00Z" });
const run = (label, terms) => {
  const r = evaluateContractPrice({ offer, terms });
  console.log(label, r.state, r.reason ?? "", r.evidence.difference_per_unit ?? "");
};

run("buyer's check, supplied 0.04:", [term("0.04")]);
run("same offer, agreed 0.06:     ", [term("0.06")]);
run("two versions, no precedence: ", [term("0.04"), term("0.06", "2")]);
run("offer with no terms:         ", []);
```

```text
buyer's check, supplied 0.04: contradicted price_mismatch 0.02
same offer, agreed 0.06:      verified
two versions, no precedence:  indeterminate precedence_unresolved
offer with no terms:          indeterminate no_applicable_term
```

The labels in that output are the rule's own. In this rule the result's
evidence also carries the offer, the selected term's price and the
difference, so a reader holding only A can read those figures. Reading them
is not replaying the selection.

Corrections welcome.
