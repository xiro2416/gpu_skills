# Profiling and diagnosis

## Establish what runs

Follow a representative request from the real entrypoint to the caller. Record the command, model, precision, device placement, backend, workers, queue limits, warmup and cache state. Verify actual batch membership and execution paths. Reuse an existing baseline when these match.

Define a successful result and its timing boundary. Keep client pacing, arrival spread, input mix, deadlines and failure accounting fixed. In a closed loop, faster responses change how many requests arrive. Report offered and completed work over the same window.

## Find the first divergence

Select actual median, tail and incomplete requests with comparable input lengths and cache states. Join events by request, generation, batch and device. Align clocks before subtracting timestamps. Trace the same result through each boundary.

| Interval | What to distinguish |
|---|---|
| Input to eligibility | Required context, freshness, approval or playback dependency |
| Eligible to submitted | CPU preparation, available slots, locking, queue age and transport |
| Submitted to device start | Stream dependencies, prior batches and pending transfers |
| Device start to finish | Batch duration, useful positions, collective waits and overlap |
| Finished to consumed | Completion detection, worker wakeup, state commit and delivery |

Use request timelines for latency and the saturated resource's service demand for throughput. Merge overlapping intervals per device. Intersect idle time with the periods when compatible work was ready. Summing stage percentiles cannot reconstruct a slow request.

**Example.** A worker finishes at 15 ms. Its consumer resumes at 145 ms. Another required input arrives at 120 ms. Under that schedule, eliminating the 130 ms handoff delay can advance the join by at most 25 ms.

## Choose the measurement

- Start with application events. Use a system trace such as Nsight Systems to locate host stalls, device gaps and stream dependencies. Correlate busy intervals with batch width, accepted output and bytes per result.
- Check clock drift, dropped records, counter support, scope and normalization. Compare instrumented and ordinary runs for observer effects. Keep intrusive profiling out of the score.
- Divide board energy change by elapsed time or time-weight power samples. Report individual devices, total watts and the utilization aggregation method. Use busy intervals for diagnosis and the agreed full window for acceptance.
- Check conditional ceilings. If a fixed final 5 s of a 60 s test averages 10% activity, the full time-weighted average can reach at most 92.5% with that ending.

## Interpret the result

When concurrency rises, compare arrival and completion rates, queue age and per-client progress. Find the first queue that grows while downstream capacity is available. If all downstream resources stay busy, check batching efficiency, interference and the sustainable completion rate.

Report quality, completed work meeting deadlines and latency with its sample count. Separate intentional silence, rejection, cancellation, timeout and work still in flight. For streaming, distinguish first usable output, interruptions, unplanned gaps and final consumption. Check per-client progress for starvation.

Verify that the change ran often enough to test the prediction. Zero cache hits call for checking activation. A local gain with flat end-to-end results calls for checking overlap, frequency and displaced waits. If power rises while completions fall, compare useful work, padding, speculation and resource contention.
