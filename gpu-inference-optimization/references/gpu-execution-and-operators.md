# Explain device performance

## Separate activity from efficiency

Compare full-window measurements with periods of sustained device work. Inspect each device separately. Check power limits, clocks, throttling and competing processes before attributing changes to the application.

| Observation | Next check |
|---|---|
| Frequent gaps between kernels | Match host submissions, transfers, stream waits and device start times |
| High GPU-Util, low SM activity | Inspect launch grids, available thread blocks and uneven work across multiprocessors |
| Active SMs, low instruction issue | Measure eligible warps, memory dependencies, synchronization and instruction dependencies |
| High bandwidth demand | Compare measured bytes per useful result with weight, activation, KV and intermediate sizes |
| Low matrix pipeline activity | Check operation mix, matrix shapes, data types, conversions and actual kernel selection |
| Busy ranks with low progress | Separate local computation, data exchange and time waiting for peers |

Inspect kernel families weighted by their contribution to the target workload. Use counters for the relevant architecture. Occupancy describes resident warps. A warp can be resident while waiting for data. Stall fractions can overlap across warps and cannot be converted directly into recoverable milliseconds.

## Estimate the limiting resource

For the same operation and precision, estimate compute time as required operations divided by attainable operations per second. Estimate memory time as bytes moved divided by sustainable bandwidth at the relevant memory level. The larger estimate gives an optimistic bound when the two overlap. Check launch overhead and serial dependencies separately.

For example, a decoder reading about 3.45 GB at one position and 3.47 GB at sixteen suggests that sharing one weight pass across more useful positions could help. Check actual positions and compare the reads with layer sizes. A valid KV cache saves prior context work while new queries still use model weights.

## Choose the implementation

- For launch gaps, assess CUDA Graph replay, persistent execution or fusion. Include capture coverage, padding, fallback and intermediate traffic.
- For dense projections, measure the real GEMM dimensions, layout and dtype. Packed prefill can have hundreds of token rows from a few requests. Consider offline cuBLASLt plan selection and persistent workspaces for compatible shapes.
- Key cached plans by hardware, software compatibility, precision, layout, shape and workspace limits. Preserve the intended low-bit path unless a conversion is authorized and measured.
- Recheck output and state updates across legal shapes and concurrent streams. Compare operator time and application results after reintegration.
