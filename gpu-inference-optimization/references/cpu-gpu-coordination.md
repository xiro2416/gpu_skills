# CPU–GPU coordination

Use the question that matches the trace. Predict which event should move earlier or which work should disappear.

## 1. Why is the GPU waiting for the CPU?

**Advance batch preparation.** At the end of batch A, was any input for B already eligible? Compare eligibility, preparation start, submission and device start. If B was submitted on time, inspect stream ordering instead.

While A runs, select ready requests for B and prepare independent features, input packing and metadata. Stage them in a free buffer. Leave result-dependent tokens and final membership open until dispatch. Recheck cancellation, source freshness and slot ownership before submission.

Compare the gap before B starts and the fraction of previews actually used. SGLang's overlap scheduling is a useful design reference.

## 2. Why is the CPU waiting for the GPU?

**Synchronization.** Identify the exact value needed by the next CPU operation. Trace scalar reads such as `.item()`, Python branches on device results, blocking `.cpu()` copies, device-wide waits and allocator stalls.

For example, record an event after inference. Let a copy stream wait on it, enqueue a readback into pinned storage and record completion. Resume the consumer when the data is ready. Meanwhile, the host can submit independent work. Verify that the next useful step begins earlier.

## 3. Why are we reconstructing the same information repeatedly?

**Persistent batch and incremental state management.** Compare the number of changed slots with the number rebuilt or uploaded. Continuous batching determines who runs each step. A persistent batch retains the storage and mappings between steps.

```text
Logical slot       0   1   2   3   4   5
Step N             A   B   C   D   E   F
Step N+1           A   B   G   D   E   F
```

Only slot 2 changes owner. Once C's final readers retire, invalidate its mappings, advance the slot generation and initialize G's private state. Reject late completions for C by checking the generation. Retain the other requests' valid KV mappings and update only changed fields such as token IDs, positions, lengths and page entries.

If the backend requires dense rows, maintain a logical-slot-to-row map and patch moved rows. Compare against a full rebuild under arrival, cancellation, compaction and immediate slot reuse. Check outputs, state isolation, preparation time and bytes uploaded. See vLLM Model Runner V2 for related design patterns.

## 4. Why are we transferring so much data, so frequently?

**Transfer volume and frequency.** Count copies and bytes per useful result in each direction. For many small uploads, pack changed descriptors into a contiguous transfer. For repeated large uploads, keep valid data resident. For readback, request only the scores or slices the consumer needs through supported backend interfaces.

Include packing cost, buffer lifetime and any delay introduced by coalescing. Preserve complete outputs where required.

## 5. Why can't independent operations progress simultaneously?

**Execution overlap.** Trace explicit events, implicit stream ordering, host submission and shared scratch buffers. Reuse two staging buffers when preparation otherwise overwrites inputs still in flight. Fence each buffer at its last reader.

Compare the best legal serial path with concurrent execution of the same work, including transfers and final completion. Check progress on both streams and whether contention lengthens the critical operation.

## 6. Why does increasing concurrency fail to increase throughput?

**Resource contention and scheduling.** Find the first growing queue as load increases. If compatible work waits beside free slots, inspect dispatch restrictions. If all slots are occupied, separate active execution from completed work awaiting retirement. If all users already participate, inspect useful positions, shared bandwidth and downstream backpressure.

Use `runtime-and-scheduling.md` for admission and placement decisions. Check completed work, per-client progress and tail latency under the same workload.
