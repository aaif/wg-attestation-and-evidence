# Worked Cases for Retries After Reply Loss

An agent requests a USD 25 refund. The reply never arrives. A second request
names the same payee and amount but carries a fresh attempt ID. Should the
target hold it, refuse it as a duplicate, or accept a second refund?

This extends the assurance table in the [working group proposal](https://github.com/aaif/working-group-proposals/issues/6).
The payment dispute cases in [#2](https://github.com/aaif/wg-attestation-and-evidence/pull/2)
ask how to count orders. Here the reviewer also needs to know what the
target could see **when the next write was requested**.

**Source and scope.** The synthetic vectors come from [Ambit](https://github.com/ambit-protocol/ambit),
an open verification profile for single-action receipts. See the repository's
`LICENSE`, `NOTICE` and `PROVENANCE.md` for Apache-2.0 and MIT terms.
The existing cases test receipt and history checks. The separate
`reply-loss-1` scenarios illustrate one target's decisions for discussion.
They introduce no working group requirements or changes to the profile.

## Row 1 — Acting-side-only evidence

“I retried the refund” and “I issued a second refund” fit the same two
outgoing calls. The agent can report a missing reply even if the target
already posted the first refund. A reviewer with only that log cannot tell
a duplicate from a separately approved second order.

| Case in `receiver-2/cases.json` | What the reviewer can establish |
| --- | --- |
| `no-rail` | The issuer's own confirmation says `refunded`. Both `receipt` and `readback_meaning` return `ok`. The outcome remains `not_established`. |
| `retry-missing` | The query lists two attempts. Without the target history, reconciliation returns `history_absent`. Even the number of postings is unknown. |

## Row 2 — Observer-preserved evidence at the target

The target keeps its own approved refund order, current revision, payee
and amount. It reserves one registration per order before dispatch and
records the active attempt there. On success it links the registration to
a posting in its ledger. A reviewer can follow that link independently of
the agent's copy of the reply.

In `reply-loss-1/cases.json`, registration `S7` ties attempt `a1` to order
`R7`, revision 3. In `posted-duplicate`, the readback references `L9` and
the ledger entry at `L9` matches the order, revision, payee and amount.
In `wrong-posting`, the supplied entry has ID `L8`. The check returns
`MISMATCH` and leaves the refund unresolved.

The existing history cases isolate the posting count. They run independently
of the registration example. In `receiver-2/query.json`, the order is
`refund-47` and the attempts are `try-1` and `try-2`.

| Case and history under `receiver-2/` | Finding for the requested window |
| --- | --- |
| `retry-once` · `one.json` | Both attempts point to `post-9`. The result is `single_effect`. |
| `retry-twice` · `two.json` | The second points to `post-10`. The result is `duplicate_effect` for the same order. |
| `retry-short` · `short.json` | Coverage ends one second early. The result is `history_incomplete`. |
| `retry-empty` · `empty.json` | Neither attempt has a posting in the supplied view. The result is still `history_incomplete`. |

Two cross-checks show why counting records can mislead. In
`citations-2/cases.json`, `X-AT-shared` and `X-AT-shared-two` both verify
the same cited child twice, yet the histories yield `single_effect` and
`duplicate_effect` respectively. In `receiver-3/cases.json`, `grant-repeated`
counts two observations of one USD 15 posting once. Adding USD 30 stays
`within_grant` under a USD 50 limit.

These counts depend on the supplied history. Its origin and coverage need
independent support. Even `retry-once` reports `outcome: not_established`.

## Row 3 — Both sides and the timing boundary

Read each scenario in `reply-loss-1/cases.json` from left to right, starting
with a fresh copy of the target records. The agent reports a lost reply for
`a1`. The target still has an open registration. Compare the next request
with the target's approved order and revision, including approval `P7`,
payee `acct-A` and 2,500 US cents. A fresh attempt ID alone leaves that
business intent unchanged.

| Scenario | Evidence available at the decision |
| --- | --- |
| `reply-lost`, `new-attempt` | The missing reply leaves `a1` `UNRESOLVED`. Attempt `a2` on the same terms gets `HOLD` pending reconciliation. |
| `posted-duplicate` | The target has confirmed `L9` before `a2` arrives. The same request now gets `REJECT_DUPLICATE`. |
| `still-open`, `release-once` | An attempt that could still commit keeps the retry on hold. Once the target confirms no execution and closes `a1` against late execution, it releases `S7`. Admitting `a2` immediately occupies it again. Attempt `a3` gets `HOLD`. |
| `stale-closure` | Replaying the closure for `a1` after admission of `a2` yields `MISMATCH`. The old closure cannot release the new attempt. |
| `second-order`, `reused-approval` | After `L9`, order `R8` revision 1 has its own approval `P8`. Identical payee and amount get `ACCEPT`. Substituting `P7` yields `MISMATCH`. |
| `old-revision`, `changed-payee` | A stale revision or a different payee fails the comparison with the approved terms. Both return `MISMATCH`. |

`ACCEPT` means admission to attempt a write. The example assumes a target
that can reserve the order atomically and close an attempt definitively.
The offline replay simulates those steps in order and sends no writes.

## Why this set for the table

Hold the request fixed and change when the reviewer sees the ledger entry.
The decision moves from hold to refusal. Hold the amount and payee fixed
and supply a separately approved order. The decision moves to acceptance.
The same distinction arises for an access grant when two calls name the
same account and role but only one approved access ticket exists.

Signature verification makes a signed record tamper-evident under the
selected trust settings. In `ambit-receipt-v1/fixed/`, `valid-hybrid.json`
returns `ok` and `changed-amount.json` returns `invalid_signature`.
Verification covers records on connected tool paths only. It establishes
neither agent safety nor settlement, and cannot detect writes outside those paths.

**Open questions**

- If the target offers no independent readback, what other evidence could resolve a hold, and who should review it?
- What evidence shows that a timed-out attempt can no longer commit, especially when the ledger lags?
- When an order is revised, how should a reviewer distinguish a correction from authority for another effect?

## Replay

Use Node.js 24.22.0. After checkout, all checks run offline with no package
installation. Paths above are relative to `test-vectors/`.

```sh
git clone https://github.com/ambit-protocol/ambit.git
cd ambit
git checkout --detach b27bd9d7841c07dbc5d335ad2ce8f8c7ca2e934e
```

<details>
<summary>Check the SHA-256 digests of the case files and replay script</summary>

```sh
shasum -a 256 -c <<'SUMS'
c9d27ba61f5e4e9fd20ccddb333e67d12fb268baf842b34446e24335358dce24  test-vectors/reply-loss-1/cases.json
8c72f00e9533f6419b55393ec60361948e160f5a500c271dd58551b14e9e0f3c  test-vectors/reply-loss-1/check.mjs
ab716c8cbed446a24223b0698e7543e1b1ac29c6583e837561ac46897d1e9913  test-vectors/receiver-2/cases.json
0c6b0a711d66c448c4798e1e93a97fc35f85d5fc76856972473f5df47f31b798  test-vectors/receiver-2/self-report.json
f32ea626b9fc835f8feb62aa55060648793e5f14593725f41679b2c0a99ba130  test-vectors/receiver-2/self-report-readback.json
2af2e95f7f4f08e4110a57b50ecc8df8277a11e5015cd2498d241e44c87ef938  test-vectors/receiver-2/query.json
8029e8e26703a5ece34f57d65d551318e096cc72b336bbeabd7f3065f6e2b778  test-vectors/receiver-2/one.json
8ba5722347082ee5d275d71f3850cae2a94b9f402e3ddc02f69434ee720cefc9  test-vectors/receiver-2/two.json
02e62b9f871107e1c43495924803b28f4094c8679d0404a11707d6cbf9605d48  test-vectors/receiver-2/short.json
49f0e0fa4d606088a7f21f70153375b817ca7e7ca0063d41bec8d7207242769f  test-vectors/receiver-2/empty.json
8f679143c6d492a8c2067a5a1f3d8cb41db7ae3f5b9830e0bd75210e5832e109  test-vectors/receiver-3/cases.json
04c04285a302f8cab44e3cc61571af133b7df3fa20e3af67789d9533980a2ce3  test-vectors/receiver-3/repeated.json
dba5bd28dc46ec82d0ba803c1806e65538fd0c025f73adbb02ee01fe9a321985  test-vectors/citations-2/cases.json
74ab31a64d9b1f5f6981f1466a9cd9dd542fb0b72c1fee3cc9047127c09c978d  test-vectors/ambit-receipt-v1/fixed/valid-hybrid.json
6dadea8fc35808da9d9638384c937178452a41357f3d37dbe900021dcd318a25  test-vectors/ambit-receipt-v1/fixed/changed-amount.json
SUMS
```

Expect `OK` for each file.

</details>

```sh
node test-vectors/reply-loss-1/check.mjs
# reply-loss-1: 11/11 scenarios and 11/11 existing controls passed
node tools/case-runner.mjs retry-once
# Inspect checks.reconciliation.code (single_effect) and checks.outcome.code (not_established).
npm test
# 37 fixed vectors matched, 31 tests passed, 0 failed, then the same reply-loss-1 summary.
```

The standalone script checks every step against its expected result and
runs the existing controls through the repository's case runner. For an
individual control, substitute its ID for `retry-once`. Exit zero from the
case runner means it produced a report. The finding is in the report.
