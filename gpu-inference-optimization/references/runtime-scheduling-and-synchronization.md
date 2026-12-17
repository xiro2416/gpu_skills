# Runtime scheduling and synchronization

## Trace a blocked handoff

Identify the waiter, the event that wakes it, resources held and independent work that could proceed.

- For slow IPC, separate time before send, transport, receiver wakeup, reading and deserialization. A worker blocked writing replies may stop draining requests. Compare outstanding bytes and reader progress before splitting the paths.
- For CPU delays, compare thread CPU time with wall time, runnable delay, lock ownership and GIL contention. Use threads for I/O or native work that releases the GIL. Consider processes for Python contention after accounting for serialization and replicated state.
- For a delayed result, timestamp worker finish, notification, consumer wakeup and state commit. Shorten the handoff that delays useful work.

## Remove exposed CPU–GPU waits

| Pattern | What to check | Implementation option |
|---|---|---|
| Per-token `.item()`, tensor truth test or Python branch on a GPU result | Does the host need that value now? | Keep selection on device or read several decisions together |
| `.cpu()` or blocking device-to-host read | Which consumer needs CPU-visible data? | Copy into a leased pinned buffer and notify the consumer after completion |
| Device synchronization after each step | Which producer must finish before the next operation? | Use a stream event for that dependency and submit independent work |
| Allocation or deallocation stalls | Does the trace show allocator growth, reclamation or cross-stream reuse waits? | Reuse bounded buffers and track the final reader |
| Two streams serialize | Check implicit ordering, shared scratch, locks and host launch order | Separate workspaces and make required stream dependencies explicit |

**Example.** Record an event after inference. Let the copy stream wait on it, enqueue the readback, then record a completion event. The CPU can prepare another request while the copy runs. Consume the host buffer only after completion. If the next token depends on that result, advance another ready request in the meantime.

Keep ordered state updates short. A single writer can consume versioned completions from a bounded mailbox. Recheck ownership before publication. Cancellation revokes output authority immediately. Retire buffers and execution slots when their last operation finishes.

When host scheduling trails the GPU, examine SGLang's overlap scheduling for ways to prepare the next batch while the current one executes. Recheck which inputs depend on the current result.

## Form useful batches

At dispatch, distinguish connected clients, compatible ready work, admission capacity, free execution slots, selected requests and physical graph width. Measure accepted output separately. A 16-position verification graph might carry five users, nine real queries and seven padding positions.

| Dispatch evidence | Runtime action |
|---|---|
| Ready requests wait for admission | Separate transport credits from execution slots. Check lease duration, retirement lag and memory headroom before raising limits. |
| Free slots coexist with compatible queued requests | Check worker affinity, priority rules, batch barriers and whether one slow request blocks independent peers. |
| Every eligible user participates in a small batch | Trace upstream readiness. Check whether more committed prompt positions can fit within delivery deadlines. |
| Prefill delays ongoing generation | Bound work per visit and rotate among ready users. Track starvation, output gaps and time to first response. |

Use continuous batching where the backend supports it. Admit ready requests and retire completed ones at safe iteration boundaries. Measure the extra wait and useful throughput of any coalescing policy.

## Verify overlap

Compare the best legal serial path, each stage under the proposed resource limits and the combined path including dependencies, movement and retirement. Check progress on both streams. On multiple devices, compare per-board useful work, transfers and collective waits. MPS can enable concurrent processes while each retains its own weight allocations.
