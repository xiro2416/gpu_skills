# Computation and data reuse

Identify the consumer, which inputs changed, when the result is needed and which prior state remains valid. Separate invariant structure from mutable content.

## Choose the smallest valid update

| Repeated work | Reuse candidate | Validity check |
|---|---|---|
| Rebuilding overlapping input windows | Shared immutable spans or a bounded ring with incremental reads | Source, generation, range, wrap and reader lifetime |
| Re-encoding audio or images | Stable feature blocks or frame representations | Preprocessing, receptive field, boundary context and temporal order |
| Rebuilding token layouts and attention indices | Precomputed templates with fresh media and request mappings | Exact layout, positions, masks and lengths |
| Uploading full per-layer metadata | Persistent device tables, changed rows and device-side gather | Page ownership, row generation, retired slots and layer mapping |
| Repeating prompt computation | Verified prefix KV or recurrent checkpoints | Model, adapter, tokens, positions, attention context and state ownership |

For sliding windows, map which outputs depend on discarded or newly visible input. A bidirectional encoder can change earlier states when a suffix arrives. Shifting positional indices alone cannot repair that dependency. Recompute affected regions and compare the stable portion with full execution.

## Reduce transfers

- **Host to device.** Pack changed descriptors into a contiguous upload. Derive layer indices on device when cheaper than transferring expanded tables. For persistent batches, inspect how vLLM Model Runner V2 tracks changed rows and reuses device metadata.
- **Device to host.** Gather only the scores, indices or output slices the host consumes. Preserve the full readback path for clients that need it.
- **Across steps.** Reuse pinned staging buffers and device allocations sized to observed demand. Include packing, synchronization and memory footprint when comparing savings.
- **Across processes.** Publish a shared range and its generation when a consumer already has access to the data. Validate range availability again at dispatch.

## Check real reuse

A CPU worker can prepare likely input features during a prior batch. At dispatch, accept the preview only if the source, range and dependencies still match. A cached frame can remain valid while changed audio requires a fresh decision.

Count eligible, attempted, hit, fallback, stale, cancelled and consumed results. Test resets, eviction, wrap-around and slot reuse where relevant. A reader registered before a session reset can pass isolated tests yet receive zero live hits.

For speculation, compare accepted progress with verification cost. Separate work already launched when cancellation became known from work still preventable at that point. A later discard alone cannot establish that an earlier computation was avoidable.
