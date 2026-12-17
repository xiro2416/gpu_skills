---
name: gpu-inference-optimization
description: Diagnose and optimize high-concurrency GPU inference runtimes. Use for batching, scheduling, CPU–GPU synchronization, data reuse, latency, throughput, hardware utilization and transferring runtime optimizations across deployments.
---

# High-concurrency GPU inference optimization

Maximize useful completions under the user's latency, hardware and correctness constraints. Track hardware activity and application results separately.

Use the backend's existing operators and automatic dispatch. Kernel selection, tuning, fusion and replacement are out of scope. Use device timings and counters to guide runtime decisions.

## 1. Establish the baseline

Review prior findings. Keep the semantic reference, original performance and current best configuration distinct. Fix the workload, measurement window, success criteria and budget. Preserve required behavior, precision and dependencies.

Check the matching hardware profile under `../gpu_parameters/` when available. Confirm actual precision, shapes, cache behavior and fallback paths.

When transferring an optimization, check whether the target has the same bottleneck and which assumptions still hold. See `references/optimization-transfer.md`.

## 2. Start from the symptom

| Observation | First question |
|---|---|
| Low GPU utilization | Was useful work ready during the gaps? |
| High utilization, low power | Are small batches repeating transfers or sharing too little work? |
| High power, low throughput | How much execution produced usable output? |
| Small batches | How many compatible requests were ready at dispatch? |
| High latency | Which dependency delayed the result the user needed? |
| Long tails | Where do slow requests first diverge from typical ones? |
| Uneven device load | Which device or transfer holds back its peers? |
| Poor concurrency scaling | Which shared resource saturates first? |
| Faster component, unchanged result | Was the saving hidden by overlap, rare or offset by a new wait? |

Use `references/profiling-and-diagnosis.md` to trace the symptom and test competing explanations.

## 3. Estimate recoverable cost

Trace the path from input availability to result consumption. Who needs the result, by when, and what changed since the last invocation?

For each wait, identify what ends it, which resources it holds and what could proceed independently. Count overlapping time once. Rank changes by the delay, redundant work or data movement they could remove under load.

## 4. Choose a direction

- **Ready work waits.** Trace admission, queues, CPU–GPU synchronization and completion. Check whether compatible requests can share a batch or independent tasks can overlap. See `references/runtime-scheduling-and-synchronization.md`.
- **Work repeats.** Reuse valid features, KV state and metadata. Transfer only what changed. See `references/computation-and-data-reuse.md`.

If device execution remains dominant, report the measured capacity and remaining constraint under the current backend.

## 5. Test and verify

Predict a measurable change and run the smallest informative experiment. Check path coverage, outputs and state transitions. Group compatible changes. Isolate individual effects when attribution matters.

Compare matched, unprofiled application runs against the current best. Keep pacing and required work fixed. Confirm joint targets in the same runs, including quality, completion, tail latency and resource use.

## 6. Reassess

Keep reproducible gains and a rollback path. Separate component and application results. Investigate missing coverage, added overhead or a shifted bottleneck.

Record the best configuration, reproduction command, evidence and open questions. Keep trial history separate. Follow the agreed budget, stopping conditions and deployment instructions. See `FLOWCHART.svg` for the decision loop.
