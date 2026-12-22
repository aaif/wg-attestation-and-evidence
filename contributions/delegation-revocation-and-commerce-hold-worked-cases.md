# Worked Cases for Delegated Mandate Revocation, Ordering Ties, and Organizational Residual

Contributed by David Porto Baraldés (`@Cheliot` / Homo Universalis), mapping
existing, pinned, zero-dependency Python standard-library reference vectors
onto the working group's three assurance-table rows (`acting-side-only` /
`observer-preserved` / `both-sides & timing boundaries`), consistent with the
group's "guidance, not specifications" boundary.

**Source and provenance.** All vectors cited below are published under
Apache-2.0 (`DOI: 10.5281/zenodo.23973687`, OpenSSF Best Practices Gold
`#16118`), pinned at commit `23a956c385` in
`David-Porto-Baraldes/Viveka_Web` (`logic/human_delegation_passport/` and
`logic/sovereign_commerce/`), and independently mirror-published as standalone
pure-stdlib folios (`python3 -I`, zero third-party packages):

- `mid_execution_revocation_and_ordering_hold_vector.py` (`Apache-2.0`),
  `https://homouniversalis.ai/codex/folios/mid_execution_revocation_and_ordering_hold_vector.py`
  and live JSON bundle
  `https://homouniversalis.ai/api/sfumato/human-delegation-passport?scenario=case_1_5_3b`.
- `pacioli_x402_mpp_settlement_notary.py` & `x402_v2_mcp_http_protocol_engine.py`
  (`Apache-2.0`), testing dual-rail HTTP `402` (`x402 v2` + `RFC 9110 MPP`)
  settlement binding and double-entry conservation (`0` IEEE-754 floats).

## Row 1: acting-side-only evidence (self-report or organizational sign-off without independent witness)

An actor's uncorroborated claim — or an internal risk owner's retrospective
approval without independent ordering evidence — cannot convert an unverified
action into a technically valid execution.

| Vector / Mutant (`mid_execution_revocation_and_ordering_hold_vector.py`) | What it pins |
|---|---|
| `M01_post_revocation_step_fenced` | A delegated agent attempts a second write (`remediation_plan`) at or after human revocation (`t = 1760000075`) citing only its original multi-step grant. Must fail closed (`FENCED_COST_ZERO_STOP`). |
| `M02_tampered_pre_revocation_deliverable` | Actor presents a pre-revocation step receipt whose deliverable hash diverges from the pre-revocation transparency-log checkpoint STH (`SHA-384`). Must reject. |
| `M06_hora_tai_retroactive_bypass_blocked` | An organizational risk owner attempts to release a held execution (`attempt_retroactive_risk_override_without_witness=True`) without an independent causal witness. Must reject (`retroactive_technical_bypass_permitted: false`). |
| `M07_org_record_conflation_blocked` | An organizational responsibility record claims `affects_technical_conformance_verdict: True`. Must reject so governance metadata never overwrites technical pass/fail. |

## Row 2: observer-preserved evidence (independent transparency-log checkpoint & causal witness)

Whether a pre-revocation step is eligible — or whether a held action resolves
forward or backward — must open on an independent witness key and pre-existing
checkpoint root rather than either claimant's assertion.

| Vector / Regime (`?scenario=case_1_5_3b`) | What it pins |
|---|---|
| `regime_a_ordered_mid_revocation_pro_rata` | Step 1 (`accessibility_audit`, `t = 1760000070`) is anchored in a signed pre-revocation STH (`t = 1760000072 < revoked_at_s = 1760000075`); Step 1 remains eligible while Step 2 is fenced. |
| `M05_forged_causal_witness_key` | Provider signs a causal ordering witness with its own key instead of the independent `tlog_witness` key to release held escrow. Must reject. |
| `M04_equal_causal_sequence_rejected` | A witness record reports equal monotonic sequence numbers (`step_commit_log_seq == revocation_log_seq == 500`). Cannot claim strict ordering; must reject. |
| `M08_tampered_hold_envelope_rejected` | Any mutation to `held_in_escrow_pending_ordering` between technical containment and closure verification invalidates the JCS `SHA-384` envelope. |

## Row 3: both-sides & timing boundaries (same-second tie -> honest `HOLD`, plus dual-rail dedup)

When human revocation and an agent write share a second-resolution timestamp
(`t = 1760000075`) with no external monotonic sequence witness, the honest
verdict is `Unknown/Pending` (`HOLD`), neither inventing an order nor recording
a false denial. Across dual payment rails (`x402 v2` + `RFC 9110 MPP`), the same
request must also forbid ambiguous double-rail settlement.

| Vector / Regime (`mid_execution_revocation_and_ordering_hold_vector.py` & `wing3_mcp_a2a_commercial_gateway.py`) | What it pins |
|---|---|
| `regime_b_case_3b_same_second_tie_hold` | Revocation and Step 2 share `t = 1760000075` without a sequence witness -> `ordering_comparisons.remediation_plan = "NOT_EVALUABLE_SAME_SECOND_TIE"`, `verdict = "HOLD_PENDING_ORDERING_EVIDENCE"`, `gate_decision = "Unknown/Pending"`, `contested_disbursed_now = "0"`. |
| `regime_c1_hold_resolved_revocation_first` / `regime_c2_hold_resolved_step_first` | Once a signed `tlog_witness` monotonic sequence arrives (`rev_seq < step_seq` vs. `step_seq < rev_seq`), the hold resolves deterministically while preserving the original uncertainty in the historical technical record. |
| `M04_ambiguous_dual_rail_rejected` (`wing3_mcp_a2a_commercial_gateway.py`) | A single tool call simultaneously carrying both an `x402 v2` `PAYMENT-SIGNATURE` and an `MPP` `Authorization: Payment` credential is rejected rather than double-settling. |
| `M05_replayed_x402_nonce_rejected` / `M06_replayed_mpp_cred_rejected` | Replaying a consumed `x402` EIP-3009 nonce or `MPP` HMAC-bound challenge ID across retries fails closed without re-executing the side effect. |

## Replay (Zero External Dependencies, Python 3.11 / 3.12 / 3.13+)

```bash
git clone https://github.com/David-Porto-Baraldes/Viveka_Web.git
cd Viveka_Web && git checkout 23a956c385

python3 -I -c "import sys; sys.path.insert(0, '.'); from logic.human_delegation_passport import mid_execution_revocation_and_ordering_hold_vector as m9; print(m9.run_self_tests())"
python3 -I -c "import sys; sys.path.insert(0, '.'); from logic.sovereign_commerce import wing3_mcp_a2a_commercial_gateway as w3; print(w3.run_self_tests())"
```
