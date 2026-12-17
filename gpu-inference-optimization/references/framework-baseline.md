# Verify the execution path

Start with the command or service that produces the reported result. Follow one representative input from entry to its final consumer.

## Record what can change the comparison

- **Contract.** Define a successful unit of work, quality tolerance, response deadlines, allowed hardware and precision, and the boundary of the test.
- **Execution.** Identify loaded weights, actual dtypes, quantization, preprocessing, adapters, backend versions, devices, streams, worker ownership and memory limits.
- **Workload.** Record the arrival process, input and output lengths, shape distribution, concurrency, batching, cache state and warmup. Include long requests and post-idle behavior when relevant.
- **Evidence.** Keep the reproduction command, artifact identity, actual runtime settings and one trace showing how the output was produced.

A valid existing baseline can serve as the control. When starting from an earlier optimization, check whether its original bottleneck still exists on this target.

## Check consequential assumptions

| Intended behavior | Evidence to collect |
|---|---|
| Compiled or captured execution | Actual graph hits, shapes, fallbacks, conversions and materialized intermediates |
| Cached state | Hits after real initialization and resets, reused range, remaining work and invalidation reason |
| Dynamic batching | Ready requests, selected members and physical dimensions at each dispatch |
| Async transfer or model overlap | Producer and consumer timestamps, device intervals and completion fences |
| Multiple workers or devices | Work dispatched and retired by each owner, resource limits and synchronization |

For a deployment change, separate portable logic from topology, shape and backend choices. A scheduler can preserve deadlines while using different worker counts. Check engine, graph and tuning cache compatibility against the installed runtime and device. Rebuild only the incompatible parts through a supported path.

Choose a backend change when the measured limitation warrants its build, integration and validation cost. Compare the resulting application path with the retained baseline.
