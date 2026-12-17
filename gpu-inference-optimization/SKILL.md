---
name: gpu-inference-optimization
description: Diagnose and optimize GPU inference latency, throughput, concurrency, power and utilization from execution evidence. Applies to individual operators, model runtimes and serving pipelines across backends.
---

# GPU inference optimization

Maximize useful work under the user's performance, hardware and correctness constraints. Track hardware activity, execution efficiency and application results separately.

## 1. Establish the baseline

Review prior findings. Keep the semantic reference, original performance and current best configuration distinct. Fix the workload, measurement window, success criteria and budget. Preserve required behavior, precision and dependencies.

Check the matching hardware profile under `../gpu_parameters/` when available. Confirm actual precision, shapes, cache behavior and fallback paths.

## 2. Start from the symptom

| Observation | First question |
|---|---|
| Low GPU utilization | Was useful work ready during the gaps? |
| High utilization, low power | How often could active cores issue instructions? |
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

For each wait, identify what ends it, which resources it holds and what could proceed independently. Count overlapping time once. Estimate required arithmetic, bytes moved and available parallelism. Rank changes by their likely effect on the agreed metric.

## 4. Choose a direction

- CPU–GPU synchronization, scheduling, batching and overlap — `references/runtime-scheduling-and-synchronization.md`
- Feature reuse, KV caching, incremental metadata and transfers — `references/computation-and-data-reuse.md`
- Kernel selection, fusion, memory access and graph replay — `references/gpu-kernels-and-operators.md`

Reuse established implementations when their assumptions hold. Evaluate scheduling and operators together at the shapes the workload produces.

## 5. Test and verify

Predict a measurable change and run the smallest informative experiment. Check path coverage, outputs and state transitions. Group compatible changes. Isolate individual effects when attribution matters.

Compare matched, unprofiled application runs against the current best. Keep pacing and required work fixed. Confirm joint targets in the same runs, including quality, completion, tail latency and resource use.

## 6. Reassess

Keep reproducible gains and a rollback path. Separate component and application results. Investigate missing coverage, added overhead or a shifted bottleneck.

Record the best configuration, reproduction command, evidence and open questions. Keep trial history separate. Follow the agreed budget, stopping conditions and deployment instructions. See `FLOWCHART.svg` for the decision loop.
