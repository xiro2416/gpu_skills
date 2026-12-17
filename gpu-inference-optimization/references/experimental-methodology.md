# Run an informative experiment

## State the prediction

Write down the observed cost, proposed mechanism, expected change, competing explanation and smallest test that distinguishes them. Include a correctness check and the metric that would change the adoption decision.

For example, if a completion queue delays admission, shortening that handoff should advance the first device step for the same requests. Trace worker finish, notification, admission and first execution. An earlier notification with unchanged execution points to another dependency.

## Screen and confirm

1. Exercise the changed path with representative inputs. Check actual hits, which shapes ran, fallback rates, output coverage and state changes. Include cancellation, reuse and stream termination when affected.
2. Group compatible changes to reduce rebuilds and restarts. Attribute results to the group. Use a targeted toggle or matched replay when the next decision depends on one mechanism.
3. Compare unprofiled application runs with the current best under the same workload and hardware limits. Keep client pacing, required work and failure accounting fixed. Alternate order when drift matters. Repeat enough to resolve the claimed improvement and tail behavior. Confirm the selected artifact after a rebuild.
4. Check all joint targets in the same runs. Report quality, completed work, latency, failures and resource use with the relevant denominators. Keep the original workload separate from any capacity sweep.

## Decide what the evidence supports

| Outcome | Next action |
|---|---|
| Reproducible application gain with required behavior | Record the configuration, evidence and rollback route |
| Component improves while the application stays flat | Check frequency, overlap, shifted waits and added costs |
| No live hits or incomplete trace | Repair the probe or activation path before judging the idea |
| Power rises while useful completions fall | Inspect contention, padding, wasted work and delivery delays |
| A well-exercised change regresses | Explain the cost and record the conditions under which the variant failed |

Keep a concise record of the goal, baseline, best verified configuration, adopted changes and next bottleneck. Archive trial commands, diagnostics, negative results and remaining budget separately. Distinguish the running service from the best measured candidate. Follow the user's deployment and rollback instructions.
