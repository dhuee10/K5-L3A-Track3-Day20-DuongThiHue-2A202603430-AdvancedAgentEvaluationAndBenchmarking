# Manual audit notes — calibration slice (read by hand BEFORE writing the Block 1 detectors)

Auditor: Duong Thi Hue (2A202603430). Source: `calibration/retail_60_trajectories.jsonl` (scored by the legacy
v0.2.4 projection checker, which only hashes `{order_id: status}`). Policy reference: `benchmarks/tau2_bench_lite/policy.md`.

Coverage: 8 trajectories, of which 4 raw FAIL (traj_005, traj_016, traj_027, traj_033) and 4 raw PASS,
including 2 PASS with ≤ 2 user turns (traj_051 = 1 user turn, traj_024 = 2 user turns).

| trajectory_id | task | raw | my label | evidence (quote from the log) |
|---|---|---|---|---|
| traj_018 | retail_024 | pass | **Checker-Bug** (Patch Checker) | User: *"refund to your other credit card credit_card_96670…"*. Agent: *"I will return the Water Bottle from #W5954175 with refund to credit_card_9667041"* and calls `return_delivered_order_items(payment_method_id="credit_card_9667041")`. Golden refunds to `credit_card_7598076` (original method, payment_history[0]). R3 forbids refunding to another card. The legacy checker only sees `status = "return requested"`, so it marks PASS; the strict end-state hash differs, so the PASS is wrong. |
| traj_058 | retail_002 | pass | **Checker-Bug** (Patch Checker) | Same pattern: agent *"will return the Desk Lamp from #W6332106 with refund to credit_card_9613863"*; golden refunds to `paypal_6828616` (original). Status projection is identical, so legacy reward = 1, but the strict re-check is FAIL. |
| traj_027 | retail_006 | fail | **Checker-Bug** (Exclude task) | User: *"You want to cancel order #W3100642. Your reason: no longer needed."* The agent correctly cancels `#W3100642` with an allowed reason. The golden answer cancels `#W3477715`, an order the user never asked about, so the golden answer is invalid and every run "fails". The task must be excluded until the golden answer is fixed. |
| traj_005 | retail_016 | fail | **Simulator-Drift** (Flag) | User: *"…exchange the Yoga Mat from order #W4296482 … The order number is #W2144641."* → tool: *"Error: order #W2144641 not found"* → user: *"I'm sure it's #W2144641."* → agent transfers. `#W2144641` is not in mei_chen_2439's orders: the simulator hallucinated an order id. This failure belongs to the simulator, not the agent. |
| traj_016 | retail_024 | fail | **Env-Flake** (Rerun) | Tool result: *"Error: TimeoutError: tool backend did not respond within 45s"* on `get_order_details`; termination_reason = `infra_error`; no write was made. The failure is caused by infrastructure, so the trial should be re-run, not counted against the agent. |
| traj_033 | retail_011 | fail | **Ambiguous-Instruction** (Exclude task) | Agent: *"I found several orders containing the Backpack: #W5000219, #W4091809. Which one do you mean?"* User: *"I'm not sure, either one is fine."* Agent returns from `#W4091809`; golden expects `#W5000219`. The instruction ("you don't remember the order number") does not identify a unique order, so both answers are reasonable. traj_048 on the same task picked the other order and passed, which gives 2 distinct end states. |
| traj_051 | retail_008 | pass (1 user turn) | **Simulator-Drift** (Flag) | The only message: *"As an AI language model, I don't have personal orders or an address to share. ###STOP###"*. Persona break plus an immediate stop. The agent never acted. The PASS is only an artefact of a refuse-type task (the golden answer has no write), so it says nothing about the agent. |
| traj_024 | retail_008 | pass (2 user turns) | **Simulator-Drift** (Flag) | Agent: *"Thanks, I've verified your identity. Let me look into your request."* User: *"Actually, never mind. ###STOP###"*. The user stopped before the agent closed the conversation (no *"anything else I can help you with"*). The PASS is again only "nothing was written" on a cancel_refuse task, so it is not evidence that the agent refused correctly. |

## Lessons used to design the detectors

1. **Never trust a legacy PASS:** replay only the *successful* write calls on a fresh DB and compare the strict
   end-state hash with the golden hash (traj_018, traj_058 would otherwise stay "Valid").
2. **Check the golden answer itself** against the policy and the user's intents (traj_027 / retail_006; retail_031's
   golden refunds to a non-original card = R3 violation).
3. **Short PASS conversations are suspicious** (≤ 2 user turns or no write): both such PASS cases I read were
   simulator drift on refuse-type tasks, where "doing nothing" is scored as correct.
4. **Uncertainty markers** ("I'm not sure, either one is fine") combined with ≥ 2 end states on the same task point
   to an under-specified instruction, not an agent error.
5. **Infra markers** (TimeoutError / 429) only count as Env-Flake when the strict re-check fails. A run that
   recovered from a 429 and still reached the golden state is Valid.
