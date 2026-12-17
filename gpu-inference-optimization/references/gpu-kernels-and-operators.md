# GPU kernels and operators

## Explain active device time

Check clocks, power limits, throttling and competing processes. Rank kernel families by exposed cost and frequency across actual shapes. For a busy device, distinguish time with a running kernel from how much of the chip does useful work.

| Observation | Inspect | Candidate change |
|---|---|---|
| Few active SMs | Grid size, block distribution and tail waves | Retile, group independent rows or split work across more blocks |
| Many active SMs, few issued instructions | Eligible warps, register pressure, shared memory, barriers and dependency chains | Improve locality, pipeline loads or shorten dependencies |
| High memory traffic | DRAM bytes, cache hits, strides and temporary tensors | Coalesce accesses or fuse a producer and consumer |
| Low matrix throughput | Actual GEMM shapes, alignment, precision, conversions and dispatch | Select compatible kernels or pack useful rows |
| Many short kernels | Host launch gaps versus time inside kernels | Replay stable work with CUDA Graphs or fuse adjacent operations |

Occupancy measures resident warps. A resident warp waiting on data cannot issue a dependent instruction. Check whether other warps can issue and whether bandwidth is saturated. Stall fractions across warps cannot be converted directly to recoverable wall time.

## Estimate the limiting resource

For the same operation and precision, divide required operations by attainable throughput and bytes moved by sustainable bandwidth at the relevant memory level. The larger estimate approximates the minimum time under ideal overlap at those rates. Compare with measured execution.

For example, a decoder reading 3.45 GB at one position and 3.47 GB at sixteen suggests a similar weight sweep across both shapes. Compare with weight sizes and actual queries per step. A valid KV cache avoids earlier context work while each new query still uses the weights.

## Choose and verify an implementation

- **Matrix kernels.** Derive M, N and K from actual tensors. Packed prefill can have hundreds of token rows from a few users. Compare the installed backend with compatible cuBLASLt plans or specialized low-bit kernels. Include conversion costs and preserve the agreed precision.
- **Plan reuse.** Tune recurring shapes offline where worthwhile. Key plans by hardware, library compatibility, shape, layout, dtype, quantization and workspace limits. Keep independent scratch storage for overlapping operations.
- **Fusion.** For a chain such as bias followed by activation, estimate the intermediate write and read removed. Compare an existing epilogue or a Triton, CUTLASS or CUDA implementation against the best available path. Check register pressure, spills and numerical differences.
- **Graph replay.** Capture common shapes with stable storage. Verify dynamic inputs, valid lengths, padding isolation, fallback behavior and all state writes. Compare launch savings with the extra work from shape rounding.

Retest the real shape distribution after scheduler changes. Report both device time per useful unit and the effect on application performance.
