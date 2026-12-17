# Eliminate repeated computation and data movement

For an expensive step, identify the consumer, its deadline, the last valid result and what changed. Separate invariant structure from mutable content. Measure bytes transferred, recomputed positions and calls per usable result.

## Select the smallest valid update

| Repeated work | Reuse candidate | Validity check |
|---|---|---|
| Rebuilding overlapping input windows | Shared immutable spans or a bounded ring with incremental reads | Source, generation, range, wrap and reader lifetime |
| Re-encoding audio or images | Stable feature blocks or frame representations | Preprocessing, receptive field, boundary context and temporal ordering |
| Rebuilding token layouts and attention indices | Precomputed templates with fresh media and request mappings | Exact layout, positions, masks and actual lengths |
| Uploading full per-layer metadata | Persistent device tables, changed rows and device-side gather | Page ownership, row generation, retired slots and layer mapping |
| Repeating prefix computation | Verified prefix KV or recurrent checkpoints | Model, adapter, tokens, positions, attention context and state ownership |
| Allocating buffers each step | Reusable storage and bounded pinned staging buffers | Last consumer, transfer fence, size, dtype and alignment |

For sliding windows, map which prior outputs depend on discarded or newly visible input. A bidirectional encoder can change earlier states when a suffix arrives. Shifting positional indices alone cannot repair that dependency. Recompute affected regions and validate the stable portion against full execution.

## Prepare early, commit when valid

A CPU worker can prepare features while the GPU runs a prior batch. Bind the actual inputs at dispatch. Use the preview only if its source, range and dependencies still match. Measure preparation hits, stale previews, avoided work and fallback cost.

For repeated token metadata, consider uploading compact per-row fields once and deriving layer indices on the device. Compare reduced CPU work and host traffic with the added device operations. Keep the full binding path for unsupported layouts.

## Check usefulness and lifecycle

- Count eligible, attempted, hit, fallback, stale, cancelled and consumed results. Separate saved computation from work merely shifted earlier.
- Check initialization, resets, eviction, out-of-order completion and slot reuse where relevant. A reader installed before a session reset can pass isolated tests yet receive zero live hits.
- Compare changed-input cases as well as repeats. Identical video frames can support a different decision when the audio changes.
- For speculation, track accepted progress, verification cost and work already launched when cancellation became known. Remove work only when the live contract establishes that it is redundant or invalid.
