# Worked Cases for a Payment That Is Missing From the Record

An agent may spend EUR 0.10 in all, at most EUR 0.08 at a time, under a mandate signed by the user. It makes three payments: 0.08, 0.05 and 0.02. Each one is within the limit for one payment. Together they are 0.15. If the agent shows only the first and the last, can an auditor see that one is missing?

This page adds that case to the assurance table in the [working group proposal](https://github.com/aaif/working-group-proposals/issues/6). In [#8](https://github.com/aaif/wg-attestation-and-evidence/pull/8) the missing item is a decision; here it is a payment. The discussion is in [#17](https://github.com/aaif/wg-attestation-and-evidence/issues/17).

**Source and scope.** We made the payments for this test, between two accounts of ours, on a test network (Base Sepolia), with a test euro token of no value. The files are in [agent-payment-chain](https://github.com/robertolocatelli81-dev/agent-payment-chain/tree/a3d105e096ba68c7998a65122bf3735e99d6af83/tests/fixtures_over_the_total) (Apache-2.0), tag `v0.27.0`, commit `a3d105e`. We also wrote the tool that gives the answers. The page proposes no format and no requirement. Payments are numbered from 0, as in the file names.

## Row 1: acting-side-only evidence

Before each payment the agent asks a guard, which we also run. The guard signs its answer, and each record names the SHA-256 of the one before it.

| What the auditor is given | What can be established |
| --- | --- |
| Any one payment | Its amount and payee are within the mandate. Nothing about the total. |
| Payments 0 and 2, exactly 0.10 | Each one holds and the sum is within the limit. Our test labels, `checkout-0` and `checkout-2`, hint at a gap, but an agent need not number its payments. |
| The guard's three records: `allowed`, `refused` (`budget_exceeded`), `allowed` | What the guard answered. Not what was paid. |
| The guard's first and last record | A record between them is missing or changed. Not whether a payment was made. |

We sent payment 1 although the guard had refused it, on purpose. The guard then allowed payment 2, because it counts only what it allowed itself.

## Row 2: observer-preserved evidence

The auditor also gets the movements of the paying account, as two nodes of the network report them.

| Payments shown | Node statements | Answer of the tool | Counted | Reason | Exit |
| --- | --- | --- | --- | --- | --- |
| 0, 1, 2 | two | `mandate_exceeded` | 0.15 | over the budget | 1 |
| 0, 1 | two | `mandate_exceeded` | 0.13 | over the budget; payment 2 is not shown | 1 |
| **0, 2** | **two** | `not_established` | 0.10 | **payment 1 is not shown** | 2 |
| 1 | two | `not_established` | 0.05 | payments 0 and 2 are not shown | 2 |
| 0, 2 | one | `not_established` | 0 | two nodes are needed | 2 |
| 0, 2 | two, one without payment 1 | `not_established` | 0.10 | the nodes disagree | 2 |
| 0, 2 | two, both without payment 1 | `mandate_respected` | 0.10 | none | 0 |

The third line is the case of this page: the gap is visible, and the tool names the missing transaction. The last line is the limit of this evidence. For the last two lines we took payment 1 out of the statements by hand, and its amount out of the closing balance.

The one-node run is by [Junseong Park](https://github.com/aaif/wg-attestation-and-evidence/issues/17#issuecomment-8271018076), who made it on `v0.26.1`. `v0.27.0` gives the same answer.

**Who kept the record.** We saved the two statements, and the nodes do not sign them. Until a reader asks the nodes, they are our word, as in Row 1. The reader can ask without us. We asked two public nodes again on 1 January 2027: the same three payments in that token left the account in that period, and no others.

## Row 3: timing

- Each payment has the time of its block. Base Sepolia is a rollup; [#10](https://github.com/aaif/wg-attestation-and-evidence/issues/10) asks what such a time rests on.
- The time at which the guard was asked is the guard's own word.
- The statements run until 60 seconds after the mandate expires. They say nothing about later payments.

## Points for the table

1. **A chain shows what was taken out of its middle, not what was never written in it.** In #17 I wrote that a list supplied by the agent cannot show its own gap. That was too broad: the guard's records do show one. They cannot show a payment made without asking.
2. **Two statements that agree are not two independent observers.** Here both nodes report the same chain, and if both leave out the same payment the tool believes them.
3. **"Not established" is not "exceeded".** When the nodes report a payment that the agent did not show, the tool does not call the limit respected. It calls it exceeded only if the payments shown already pass it.

## Limits

- The account must serve only this mandate while it lasts.
- The mandate does not state the unit of its limit, `10`. The reader has to say that it means cents (`--budget-unit minor`). Read as 10 euros, the three payments are within it.
- Nothing here shows what was bought or delivered.

## Replay

On Linux or macOS, with `git` and Python 3.9 or later. After the installation the checks run offline. Totals are printed in cents.

```bash
git clone -q --depth 1 -b v0.27.0 https://github.com/robertolocatelli81-dev/agent-payment-chain
git clone -q --depth 1 -b v1.7.0 https://github.com/robertolocatelli81-dev/x402-signature-vectors
git clone -q --depth 1 -b v1.16.0 https://github.com/robertolocatelli81-dev/ap2-evidence-pack
python3 -m venv env && . env/bin/activate && pip install -q cryptography
cd agent-payment-chain/tests/fixtures_over_the_total

# the same statements without payment 1
python3 - <<'PY'
import json
for n in (1, 2):
    d = json.load(open(f"node{n}.json"))
    a = d["accounts"][0]
    a["closing"] -= a["movements"].pop(1)["change"]
    json.dump(d, open(f"cut{n}.json", "w"))
PY
sed 2d decisions.jsonl > cut.jsonl

show() {
  python3 "$@" > out.json; code=$?
  python3 -c 'import json
for r in map(json.loads, open("out.json")): print(r["verdict"], r.get("total", ""), r.get("reason") or "", *r.get("also", []))'
  echo "exit $code"
}
guard() { show ../../apc_decisions.py "$(cat guard_key.txt)" "$1"; }
spend() { show ../../apc_spend.py --user-key user.json --budget-unit minor --asked base --asked publicnode "$@"; }

guard decisions.jsonl                                                          # exit 0
guard cut.jsonl                                                                # exit 1
spend --statement node1.json --statement node2.json paid_0.json paid_1.json paid_2.json  # exit 1
spend --statement node1.json --statement node2.json paid_0.json paid_1.json    # exit 1
spend --statement node1.json --statement node2.json paid_0.json paid_2.json    # exit 2
spend --statement node1.json --statement node2.json paid_1.json                # exit 2
spend --statement node1.json paid_0.json paid_2.json                           # exit 2
spend --statement node1.json --statement cut2.json paid_0.json paid_2.json     # exit 2
spend --statement cut1.json --statement cut2.json paid_0.json paid_2.json      # exit 0
```

*Contributed by Roberto Locatelli, who maintains agent-payment-chain. Written with AI assistance. Corrections are welcome.*
