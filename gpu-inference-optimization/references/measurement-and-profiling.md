# Measure the critical path

## Follow the same work

Select actual requests near the median and tail, plus an expired or incomplete request when present. Match input size, cache state and phase where possible. Join events by request, attempt or revision, batch and device. Align clocks before subtracting timestamps across processes or devices.

| Interval | Evidence to inspect |
|---|---|
| Input available to eligible | Missing context, source freshness, prerequisites, generation or playback rules |
| Eligible to submitted | Preparation, queue age, capacity, locks, dispatch and transport |
| Submitted to device start | Stream dependencies, earlier kernels and transfers |
| Device start to finish | Kernels, copies, synchronization and overlap |
| Finished to consumed | Completion detection, callback scheduling, handoff and output delivery |

Find the first divergence on the path to the required result. Report missing timestamps as unknown. Independent stage percentiles cannot reconstruct a request. For a throughput problem, inspect time at the saturated resource alongside request latency.

**Example.** A worker finishes at 15 ms and the consumer resumes at 145 ms. The 130 ms gap warrants checking the completion queue and control thread. If another required input arrives at 120 ms, eliminating that gap alone can advance the join by at most 25 ms under the observed schedule.

## Account for time and outcomes

- Merge overlapping device intervals per device before measuring busy time. Intersect idle intervals with eligible work. A host wait may include useful device execution.
- For closed-loop tests, keep arrival spread, client pacing, playback or consumption, timeout rules and measurement endpoints fixed. Report offered work, completions meeting the objective and per-client progress. For open-loop tests, also track backlog growth.
- Separate intentional silence, cancellation, rejection, deadline expiry and work still in flight. Give the latency denominator and timeout counts together. For streams, measure first usable output, interruptions, gaps and final consumption separately.
- Keep ramp and drain in the agreed score. Show cold, steady and tail intervals separately for diagnosis. If the final 5 s of a 60 s test average 10% activity, holding that interval fixed limits the full time-weighted average to 92.5% even at 100% earlier.

## Choose the observation

Start with application events. Use a system timeline such as Nsight Systems for GPU gaps, host scheduling and stream dependencies. Use device sampling or targeted Nsight Compute replay for a specific execution question. Validate timestamp coverage, dropped records, clock drift and boundary crossings. Keep intrusive profiler timings separate from normal scores.

For power, prefer board energy change divided by elapsed time or a time-weighted sample average. Report per-device values over the same window, sum board watts and state how utilization is averaged. Compare full-window and busy-period results. Check clocks, limits, throttling and other processes. Avoid assigning a coarse power sample to a short kernel.

Verify actual counter support, scope and normalization. Record unavailable metrics and use another observation where possible. See `gpu-execution-and-operators.md` for interpreting active periods.
