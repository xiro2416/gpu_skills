# Transfer an inference optimization

Use this guide when adapting an existing runtime improvement to another GPU, workload, model or backend.

## 1. What problem did the change solve?

Recover the source trace and the implementation that actually ran. Name the bottleneck, how the change relieved it and which metric improved. Distinguish component evidence from an end-to-end result. If several changes shipped together, keep the combined result attached to the group.

## 2. Does the target have that problem?

Establish a baseline on the target with its own workload, resource limits and correctness requirements. Find the same symptom and test the proposed cause. Check for an equivalent mechanism already active on the target.

For example, a second worker can keep a spare GPU busy. On one GPU, both workers may compete for memory bandwidth. Check for independent ready work and exposed device gaps before adding another worker. The existing owner may already support overlap.

## 3. Which assumptions still hold?

| Source mechanism | Target decision |
|---|---|
| Request ordering, deadlines and cancellation | Preserve the required behavior. Map ownership and completion events to the target runtime. |
| CPU preparation, batching and placement | Reuse the scheduling logic where it fits. Set worker counts, queue bounds and batch limits from target demand and capacity. |
| Feature, prefix and KV reuse | Recheck model identity, input dependencies, invalidation and session isolation. Start with fresh target state. |
| Buffer pools, IPC and asynchronous copies | Verify supported interfaces, layout, lifetime and synchronization. Recreate process-local handles and bindings. |

Record each consequential mechanism as already present, reused, adapted, deferred or incompatible. Give the evidence behind the decision. Preserve the target's operator implementations and precision.

## Verify the transfer

Check one representative request, then concurrent requests through the target entrypoint. Verify actual hits, output quality, cancellation, slot reuse and streaming completion where affected. Compare performance against the target baseline. Report functional compatibility and performance gains separately, including regressions and the rollback route.
