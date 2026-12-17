# Runtime and scheduling

## Where is a ready request waiting?

Identify the waiter, the event that wakes it, resources held and independent work that could proceed.

- For slow IPC, separate time before send, transport, receiver wakeup, reading and deserialization. A worker blocked writing replies may stop draining requests. Compare outstanding bytes and reader progress before splitting the paths.
- For CPU delays, compare thread CPU time with wall time, runnable delay, lock ownership and GIL contention. Use threads for I/O or native work that releases the GIL. Consider processes for Python contention after accounting for serialization and replicated state.
- For a delayed result, timestamp worker finish, notification, consumer wakeup and state commit. Shorten the handoff that delays useful work.

Keep ordered state updates short. A single writer can consume versioned completions from a bounded mailbox. Recheck ownership before publication. Cancellation revokes output authority immediately. Retire buffers and execution slots when their last operation finishes.

## Why is the selected batch small?

At dispatch, distinguish connected clients, compatible ready work, admission capacity, free execution slots, selected requests and physical graph width. Measure accepted output separately. A 16-position verification graph might carry five users, nine real queries and seven padding positions.

| Dispatch evidence | Runtime action |
|---|---|
| Ready requests wait for admission | Separate transport credits from execution slots. Check lease duration, retirement lag and memory headroom before raising limits. |
| Free slots coexist with compatible queued requests | Check worker affinity, priority rules, batch barriers and whether one slow request blocks independent peers. |
| Every eligible user participates in a small batch | Trace upstream readiness. Check whether more committed prompt positions can fit within delivery deadlines. |
| Prefill delays ongoing generation | Bound work per visit and rotate among ready users. Track starvation, output gaps and time to first response. |

Use continuous batching where the backend supports it. Admit ready requests and retire completed ones at safe iteration boundaries. Measure the extra wait and useful throughput of any coalescing policy.

## Would another worker or device help?

Check whether independent work is queued on a busy owner while a compatible peer is idle. Compare queue age, state affinity and the cost of moving inputs or rebuilding private caches. Preserve one authoritative claim per request.

On multiple devices, compare useful progress per board, transfers and collective waits. Additional processes can duplicate weights even under MPS. Check whether improvements for one stage delay the next consumer or starve another request class.
