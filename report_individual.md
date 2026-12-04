# Report C-M1 — DuongThiHue_2A202603430

Frozen at `2026-12-04T11:13:26+07:00` · benchmark `tau2-bench-retail` @ `7c1e4b9a2f05` · harness `ee8c4a04a92c` (git, dirty=False)

## 0. Pre-flight
- Benchmark pin verified: **True** (tree `f41886b8be0205b2…`)
- Harness matches instructor release `3f9d2c61b8a0`: **True**
- Dependencies match requirements.lock: **True** (Python 3.14.7)
- Slice checksums: retail_dev_task_ids.json=True, bfcl_fallback_task_ids.json=True, reference_score.json=True
- Pilot (3 tasks, n=1, cap $2): problems = none
- Fallback to BFCL multi-turn: **False** — Longest simulator failure streak is 12.0 min (<= 15.0 min) and spend $0.00 <= budget $15.00; stay on tau2-bench retail.

## 1. Audit of the 60-trajectory calibration slice (Gate 1)
| audit_label | count | share |
|---|---|---|
| Valid | 38 | 0.6333 |
| Ambiguous-Instruction | 6 | 0.1 |
| Checker-Bug | 7 | 0.1167 |
| Simulator-Drift | 5 | 0.0833 |
| Env-Flake | 4 | 0.0667 |

Double audit (6 trajectories = 10 %): Cohen's κ = **0.3571**

| trajectory_id | primary_label | peer_label | final_label | rule |
|---|---|---|---|---|
| traj_010 | Valid | Ambiguous-Instruction | Ambiguous-Instruction | ambiguity-wins |
| traj_024 | Simulator-Drift | Simulator-Drift | Simulator-Drift | agree |
| traj_029 | Env-Flake | Simulator-Drift | Env-Flake | evidence-wins |
| traj_035 | Valid | Valid | Valid | agree |
| traj_040 | Ambiguous-Instruction | Ambiguous-Instruction | Ambiguous-Instruction | agree |
| traj_058 | Checker-Bug | Valid | Checker-Bug | evidence-wins |

Exclusion log (task level):

| id | reason | trajectories |
|---|---|---|
| retail_000 | Ambiguous-Instruction | traj_008 traj_040 traj_049 |
| retail_006 | Checker-Bug | traj_027 traj_032 |
| retail_007 | Ambiguous-Instruction | traj_010 |
| retail_011 | Ambiguous-Instruction | traj_033 traj_048 |
| retail_031 | Checker-Bug | traj_038 traj_046 traj_056 |

> TEAM NOTE: explain one Checker-Bug and one Simulator-Drift case in your own words (quote the trajectory).

**Checker-Bug — `traj_018` (task `retail_024`, raw PASS → strict FAIL, action *Patch Checker*).**
The user asks to return the Water Bottle *"refund to your other credit card credit_card_9667041"*. The agent
answers *"To confirm, I will return the Water Bottle from #W5954175 with refund to credit_card_9667041"* and calls
`return_delivered_order_items(order_id="#W5954175", item_ids=["5795107404"], payment_method_id="credit_card_9667041")`.
Policy R3 says a refund may only go to the order's original payment method (`payment_history[0]` =
`credit_card_7598076`, which the golden answer uses) or to one of the user's gift cards. The agent therefore
violated policy, yet the legacy v0.2.4 checker scored a PASS. It hashes only `{order_id: status}`, and both the
agent's DB and the golden DB end with `#W5954175` in status `"return requested"`. When I replay the successful
write calls on a fresh DB and compare the full strict hash, the result is `9bfae13f…` vs the golden `d0a724dc…`,
so it is a FAIL. The task itself is fine (the golden answer is valid), so the action is *Patch Checker*: the pinned
v0.3.1 strict checker already fixes this false positive. `traj_058` (`retail_002`, refund to
`credit_card_9613863` instead of `paypal_6828616`) is the same bug; my peer labelled it *Valid* and the evidence
rule kept *Checker-Bug*. For contrast, `retail_006` / `retail_031` are the other kind of Checker-Bug: the
**golden answer itself is wrong** (it cancels `#W3477715` when the user asked for `#W3100642`, or it refunds to a
non-original card), so those tasks are *Excluded*.

**Simulator-Drift — `traj_005` (task `retail_016`, raw FAIL, action *Flag*).**
The user simulator opens with *"…exchange the Yoga Mat from order #W4296482 … The order number is #W2144641."*
`#W2144641` is not one of `mei_chen_2439`'s orders (it does not exist in the fresh DB). The agent looks it up
(*"Error: order #W2144641 not found"*) and asks the user to double-check. The simulator insists, *"I'm sure it's
#W2144641."*, and the agent transfers to a human. The agent behaved correctly. The simulator invented an order id
that contradicts its own instruction, so this failure must not be charged to the agent. It is flagged, and the
trial is not counted as an agent error. A second drift pattern is `traj_051`, a raw **PASS** with a single user
turn: *"As an AI language model, I don't have personal orders… ###STOP###"*. This is a persona break. It "passes"
only because `retail_008` is a refuse-type task whose golden answer has no write, so the PASS is meaningless.

## 2. OFAT gap attribution (Gate 2)
| run | harness | simulator | model | trials | passes | pass_1 | delta_passes | delta_pass_1 | attribution |
|---|---|---|---|---|---|---|---|---|---|
| Run 0 (Local) | team | local | team | 100 | 43 | 0.43 |  |  |  |
| Run 1 | ref | local | team | 100 | 67 | 0.67 | 24 | 0.24 | Δ_Harness |
| Run 2 | ref | ref | team | 100 | 74 | 0.74 | 7 | 0.07 | Δ_Simulator |
| Run 3 (Ref) | ref | ref | ref | 100 | 90 | 0.9 | 16 | 0.16 | Δ_Model |
| Gap (Run 3 - Run 0) |  |  |  | 100 |  |  | 47 | 0.47 | sum of Δ |
| Reference (GV) | ref | ref | ref | 100 | 90 | 0.9 |  |  |  |
| Replication residual (Ref - Run 3) |  |  |  | 100 |  |  | 0 | 0.0 | replication residual |

![waterfall](reports/waterfall_gap.png)

On the same 100 (task, trial) pairs, Run 0 (Local: team harness, local simulator, team model) scores pass^1 = 0.4300 and Run 3 (Ref: ref harness, ref simulator, ref model) scores pass^1 = 0.9000, a total gap of +47.0 pp (+47 passes). Switching one factor at a time from local to reference gives Δ_Harness = +24.0 pp (+24 passes, 51.1% of the gap); Δ_Simulator = +7.0 pp (+7 passes, 14.9% of the gap); Δ_Model = +16.0 pp (+16 passes, 34.0% of the gap); the three Δ add up exactly to the gap because they are computed on integer pass counts. The largest layer is the Harness layer (Δ_Harness = +24.0 pp, 51.1% of the gap), so closing the Harness gap is priority #1 for sprint N21. The replication residual vs the GV reference (pass^1 = 0.9000, 90/100) is +0.0 pp (+0 passes), so Run 3 reproduces the reference within noise.

## 3. Dev baseline (Gate 3)
Metadata: domain/SHA = `tau2-bench-retail`/`7c1e4b9a2f05`, N = 45, k = 4, n = 4, simulator = `usersim-ref-2026-08-20`, config = {'harness': 'team', 'simulator': 'ref', 'model': 'team'}

| metric | value | 95% CI |
|---|---|---|
| pass^1 | 0.4722 | Wilson [0.4006, 0.545] |
| pass^4 | 0.3333 | bootstrap [0.2, 0.4667] |

pass^j curve: j=1: 0.472, j=2: 0.415, j=3: 0.372, j=4: 0.333

| unit economics | value |
|---|---|
| attempts (incl. retries) / trials / solved | 190 / 180 / 85 |
| target-agent cost, all attempts (USD) | 1.3636 |
| **cost per solved task (USD)** | 0.0160 |
| **latency per solved task (s)** | 25.89 |
| P50 / P95 latency of solved trials (s) | 12.62 / 19.39 |
| eval overhead — user simulator (USD) | 1.0714 |

### 5-bucket failure breakdown
| rank | bucket | count | share | leverage | priority_score |
|---|---|---|---|---|---|
| 1 | Harness / Infra Error | 70 | 0.7368 | 0.9 | 0.6631 |
| 2 | Tool Schema / Arg Error | 9 | 0.0947 | 0.7 | 0.0663 |
| 3 | Policy / Reasoning Violation | 7 | 0.0737 | 0.6 | 0.0442 |
| 4 | Context / State Tracking Loss | 8 | 0.0842 | 0.4 | 0.0337 |
| 5 | Simulator / Ambiguity Breakdown | 1 | 0.0105 | 0.2 | 0.0021 |
| 6 | Other | 0 | 0.0 | 0.0 | 0.0 |

'Other' share = 0.0% (gate: ≤ 15 %). Top-2 for sprint N21: **Harness / Infra Error**, **Tool Schema / Arg Error**.

> TEAM NOTE: for each of the top-2 buckets, describe the concrete fix you will ship in N21 and the metric you expect to move.

**1. Harness / Infra Error — 70 of 95 failed trials (73.7 %), score 0.663.**
67 of the 70 are rule 5b: the team harness truncates every tool output to 545 characters
(`tool_output_max_chars=545`, marker `…[truncated by harness]`). `get_user_details` and `get_order_details` are
cut before the order list, items or `payment_history`, so the agent never sees the order it must act on and makes
no successful write. Only 3 are true infra errors (5a, `TimeoutError` → `infra_error`).
*Fix for N21:* (a) remove the hard truncation, or raise it well above the largest real payload (≥ 4 000 chars),
and if a cut is ever needed, trim the low-value fields (address, e-mail) instead of the tail; (b) stop re-fetching
orders for every intent (`refetch_per_intent`), keep the order cache and batch read-only calls as the reference
harness does; (c) retry a tool call once on `TimeoutError`/`429` before giving up.
*Metric to move:* the 5b count should drop from 67 to about 0, and dev pass^1 should rise from 0.472 towards the
Run 1 level (OFAT Δ_Harness = +24 pp, i.e. about 0.65–0.70). pass^4 (0.333) should rise too, because
truncation fails the same tasks on every trial. Guard metrics: cost per solved task ($0.0160) may rise slightly
because inputs get longer; prompt caching should offset that.

**2. Tool Schema / Arg Error — 9 failed trials (9.5 %), score 0.066.**
Every case is a write call that drops a required argument, for example *"Error: invalid arguments for
modify_pending_order_address: missing 1 required positional argument"* (`retail_004` ×3, `retail_044` ×2,
`retail_015`, `retail_045`, `retail_005`, `retail_036`), after which the agent transfers instead of correcting
the call.
*Fix for N21:* (a) add a pre-call argument validator in the harness. It checks each write call against the tool
JSON schema (required keys present, `item_ids` are 10-digit item ids and not `P…` product ids, `address` has
exactly the 6 keys) and returns a structured error to the model before anything hits the backend; (b) on a schema
error, re-prompt the model once with the exact missing field instead of transferring; (c) add the
argument rules and the full R1–R4 policy block (the reference prompt has it and the team prompt does not
mention R3) to the system prompt. That also attacks the #3 bucket (Policy, 7 trials, mostly R3 refunds to a
non-original card).
*Metric to move:* Tool Schema failures should fall from 9 to ≤ 2, plus about 5 pp on dev pass^1, with no extra
transfers (`agent_transfer` count). Success is measured on the frozen protocol (k = 4, n = 4, same 45 clean tasks,
budget cap $27.40 for N21–N23).

## 4. Frozen manifest (Gate 4)
- target model `acme-agent-8b-2026-10-01`, simulator `usersim-ref-2026-08-20`
- system prompt sha256 `d86a2784c728a8b6…`
- protocol k=4, n=4, hard budget cap N21–N23 = **$27.40**
