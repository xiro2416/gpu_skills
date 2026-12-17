---
name: gpu-inference-optimization
description: Diagnose and optimize GPU inference latency, throughput, concurrency, power and utilization from execution evidence. Applies to individual operators, model runtimes and serving pipelines across backends.
---

# GPU inference optimization

Maximize useful work under the user's performance, hardware and correctness constraints. Track hardware activity, execution efficiency and application results separately.

## 1. Establish the baseline

Recover prior findings and verify what actually runs. Keep the semantic reference, original performance and current best configuration distinct. Fix the workload, measurement window, success criteria and resource budget. Preserve functional behavior, numerical requirements and causal dependencies.

Check the matching hardware profile under `../gpu_parameters/` when available. See `references/framework-baseline.md` for execution path checks.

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

Use `references/measurement-and-profiling.md` to test the explanation against actual requests.

## 3. Estimate recoverable cost

Trace input availability, eligibility, preparation, submission, device execution, completion and consumption. Identify the consumer, the time it needs the result and what changed since the last invocation.

For each wait, identify what ends it, which resources it holds and what could proceed independently. Count overlapping time once. Estimate required arithmetic, bytes moved and available parallelism. Rank changes by their likely effect on the agreed metric.

## 4. Choose a direction

Use `references/optimization-strategies.md` to compare options. Read the relevant guide.

- Eliminate repeated computation and transfers with `references/computation-and-data-reuse.md`.
- Remove unnecessary waits and increase useful parallelism with `references/runtime-and-concurrency.md`.
- Improve the remaining device work with `references/gpu-execution-and-operators.md`.

Reuse proven implementations when their assumptions hold. Evaluate scheduling and operators together at the shapes the workload produces.

## 5. Test and verify

Predict a measurable change and run the smallest experiment that can distinguish competing explanations. Verify that the new path ran and produced the required outputs and state transitions. Compare matched, unprofiled runs against the current best. Check completions, tail latency, quality and resource use together.

## 6. Reassess

Keep reproducible improvements and a rollback path. When results diverge from the prediction, check coverage, overhead and the next bottleneck. Record the decision and remaining uncertainty. Follow the agreed budget and deployment instructions.

See `references/experimental-methodology.md` for experiment design and `FLOWCHART.svg` for the decision loop.
