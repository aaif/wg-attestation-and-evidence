# Worked Cases for a Decision That Is Missing From the Record

An agent calls a tool through a gateway. A separate door decides whether the call may go ahead, and signs its decision. One day the gateway answers HTTP 402, and there is no signed decision for that call. Did the door never see it, or was its record lost?

The records that exist cannot answer this. A missing record can only be read against a statement of what the records cover, made by someone, for a stated period. This page adds that case to the assurance table in the [working group proposal](https://github.com/aaif/working-group-proposals/issues/6), next to #1 (AMEP), #2 (payment disputes), #4 (coding agents), #5 (retries) and #6 (mandates).

**Source and scope.** The records come from one of our own flows, in [horizon-shield](https://github.com/ogasurfproject-jpg/horizon-shield) (MIT), pinned at commit `3914e955d571`. They are real calls to a running service, not synthetic vectors. The agent, the gateway and the door are all run by us, The HORIZONs Co., Ltd., and the tickets in it have no monetary value. The page proposes no format and no requirement. Paths below are under `workers/hs-ledger/nenrin/seki-heartbeat/recorded/`.

## Row 1: acting-side-only evidence

### Without a statement of coverage

| Call on 2 December 2026 (`2026-12-02/`) | Gateway's answer | Door's record | What a reader can establish about the door |
| --- | --- | --- | --- |
| report | HTTP 200 | signed, admit | it decided |
| audit | HTTP 403 | signed, refuse | it decided |
| compare | HTTP 402 | none | nothing |

For `compare`, our own numbers suggest that the balance was too low and that the gateway answered before it asked the door. That is an explanation, not evidence. Nothing in the set says which calls its records cover, so "the door was not asked" stays **not established**.

### With a statement of coverage

Since 21 December the gateway keeps a log for the guarded path. Its first line each day states what the log promises to hold, from which day on, and what it does not show. Each line names the SHA-256 of the line before it. A request that cannot be logged is answered with HTTP 503 and goes no further.

| Case (`2026-12-22-coverage/`) | The call | Lines in the log | "No door decision for this call" |
| --- | --- | --- | --- |
| `compare-not-asked` | refused by the gateway, HTTP 400 `content_mismatch` | request, answer | supported |
| `report-admitted` | admitted, HTTP 200 | request, door decision, answer | contradicted |

The verdicts are those of `event_absence/v1` in [agent-evidence-verify](https://github.com/probityai/agent-evidence-vectors) 0.14.0, a released verifier that we did not write. The two calls are from the same day, the same log and the same path. The door's line is what separates them.

Three changed copies show that "supported" is not given for free. All three come back **not established**:

| Change | Reason given |
| --- | --- |
| the door's line is taken out of `report-admitted` | the observation no longer has the digest that the reader's policy names |
| the coverage of `compare-not-asked` is set to `unknown` | coverage is not established |
| the question is about an event type that the log does not list | the log could not have shown it |

This is still self-attestation. The log is the operator's own account of its own gateway. The statement of coverage makes the claim precise enough to be wrong. It does not make it true.

## Row 2: observer-preserved evidence

We have no case for this row, and we leave it empty on purpose. In this flow the party that keeps the log is also the party that would gain from a missing line. A second key of ours on the same log would change nothing.

What would fill the row is a log of the same requests kept by someone else, for example by a proxy or a network that the operator does not run, with its own statement of coverage. We would be glad to compare our day with such a log.

## Row 3: timing

| Question | What the set shows |
| --- | --- |
| Was the coverage promised before the day began? | The log says so: it started on 20 December and promises completeness from 21 December. Only the operator's clock supports this. |
| Can the day have been rewritten later? | Until its last digest was published, yes. The digest of the 22 December log (`a211f38f...`) is in [entry 569](https://ledger.horizonshield.dev/ledger/569) of our public ledger, and that entry is anchored in Bitcoin block 981266, 23 December 2026, 03:27 UTC. A change made after that block no longer matches. |
| What if the day is still open, or a request has no answer line? | The tool that makes the cases then writes coverage `unknown`, and the claim is not established. |

An anchor gives a latest time for the bytes. It says nothing about whether the lines were complete when they were written.

## Three points for the table

1. **Absence needs its own wording.** "There is no record" and "a record shows that it did not happen" are different claims. The second one needs a statement of coverage with a named party, a scope and a period.
2. **A statement of coverage should say what it leaves out.** Ours lists the requests that never reach the guarded path, such as those with an unknown token.
3. **Removal and completeness are different rows.** A chain and an anchor show that a line was not taken out later. They do not show that every line was written.

## Replay

The digests and the two cases need only `git`, `sha256sum`, `diff` and Node.js 22:

```bash
git clone https://github.com/ogasurfproject-jpg/horizon-shield
cd horizon-shield && git checkout 3914e955d571
set=workers/hs-ledger/nenrin/seki-heartbeat/recorded/2026-12-22-coverage
(cd "$set" && sha256sum -c SHA256SUMS)

# make both cases again from the day as the gateway served it, and compare
make_case() {
  node workers/hs-gateway/tools/absence_records.mjs --lines "$set/lines.json" --head "$set/head.json" \
    --request "$2" --case "hs-seki-demo-2026-12-22-$1" --out "/tmp/absence/$1" && diff -r "$set/$1" "/tmp/absence/$1"
}
make_case compare-not-asked c40c94529c5a79bd3c2a35be10b527b01a5c9464feccab996eecfe5c16c6ae4b
make_case report-admitted 0e44fa1db294f41d902b86bb2c6316f4c55ee592f48368aa43bd5c3fa323c1ba
```

The verdicts and the three changed copies, with Python 3.12 in a fresh environment:

```bash
python -m pip install -r .github/requirements/agent-evidence-verify-deps.txt
python -m pip install --no-deps --require-hashes -r .github/requirements/agent-evidence-verify.txt
python workers/hs-ledger/nenrin/seki-heartbeat/recorded/check_absence_pair.py
# expected: seven lines that begin with "ok"
```

The same steps ran in public CI on that commit: [job 158275901564](https://github.com/ogasurfproject-jpg/horizon-shield/actions/runs/51240623455/job/158275901564).

*Contributed by Toshikatsu Oga, The HORIZONs Co., Ltd. Corrections are welcome.*
