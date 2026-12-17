# Remove exposed waits and find useful overlap

## Trace one wait to its owner

For a delayed request, identify the waiter, wakeup event, resource holder and other ready work that could proceed. Follow the handoff through both processes when applicable.

| Symptom | What to separate |
|---|---|
| Slow message receipt | Time before send, time to first readable byte, delay before the reader runs, framing and deserialization |
| Queue delay with free device capacity | Transport credits, live data leases, admission limits, execution slots and actual ready work |
| Long delay after worker completion | Result visibility, notification, event-loop scheduling and consumer processing |
| Slow submission under load | CPU service time, runnable delay, lock contention, GIL contention and nested thread pools |
| Device streams serialize | Explicit events, implicit synchronization, shared scratch storage and competing hardware resources |

A reader may also write large replies. A blocked write can delay consumption of the next request. Compare outstanding bytes and reader wakeups before choosing a dedicated writer, smaller messages or a separate data path.

## Keep independent work moving

- Keep ordered state commits short. A single writer can apply versioned completion events while slow preparation, inference and output delivery run independently. Validate the request generation again before publishing.
- Bound pending work separately from execution slots. A waiting request may retain logical state while releasing a lock or CPU worker. Keep storage leased until its final reader and any device operation retire.
- Use threads for blocking I/O or native work that releases the GIL. Consider processes for measured Python contention. Include serialization, duplicate state, worker startup and scheduling overhead in the comparison.
- Prepare the next eligible group during the current execution. Let a completion event wake the consumer. Use independent buffers and check freshness at dispatch. Preserve ordering, fairness and actual downstream backpressure.
- On cancellation, revoke output authority promptly, stop unnecessary queued work and retire in-flight resources safely. Track notification, retirement and slot reuse separately.

## Test overlap

Map the actual producer, consumer, streams and workspaces. On one device, try independent ready work with separate buffer lifetimes. Across devices, compare useful work per board, transfer costs, rank imbalance and collective waits. Extra processes can duplicate weights. MPS permits sharing execution resources while each process retains its own allocations.

Compare the best legal serial path with each operation under the proposed resource limits and then with their combined execution. Include fork, join, transfers, synchronization and all output updates. Check actual stream overlap and end-to-end completion. Two streams can overlap while the original critical operation slows down.

A placement change that completes more background analyses but delays the primary response needs both outcomes reported. Count how many results reached the consumer before its decision.
