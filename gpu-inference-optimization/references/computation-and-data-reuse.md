# Computation and data reuse

Identify the consumer, which inputs changed, when the result is needed and which prior state remains valid. Separate invariant structure from mutable content.

## Choose the smallest valid update

| Repeated work | Reuse candidate | Validity check |
|---|---|---|
| Rebuilding overlapping input windows | Shared immutable spans or a bounded ring with incremental reads | Source, generation, range, wrap and reader lifetime |
| Re-encoding audio or images | Stable feature blocks or frame representations | Preprocessing, receptive field, boundary context and temporal order |
| Rebuilding token layouts and attention indices | Precomputed templates with fresh media and request mappings | Exact layout, positions, masks and lengths |
| Repeating prompt computation | Verified prefix KV or recurrent checkpoints | Model, adapter, tokens, positions, attention context and state ownership |

For sliding windows, map which outputs depend on discarded or newly visible input. A bidirectional encoder can change earlier states when a suffix arrives. Shifting positional indices alone cannot repair that dependency. Recompute affected regions and compare the stable portion with full execution.

## Can another consumer reuse the same source?

When several processes need overlapping inputs, publish immutable ranges with source and generation identifiers. Validate access and retention at dispatch. If a ring wraps, recover the exact source through the fallback path or expire the request according to its contract.

For example, two models can share the same audio samples while applying different window boundaries. Share derived features only when preprocessing and context match. A cached frame can remain valid while changed audio requires a fresh decision.

## Check real reuse

Count eligible, attempted, hit, fallback, stale, cancelled and consumed results. Test resets, eviction, wrap-around and slot reuse where relevant. A reader registered before a session reset can pass isolated tests yet receive zero live hits.

For speculation, compare accepted progress with verification cost. Separate work already launched when cancellation became known from work still preventable at that point. A later discard alone cannot establish that an earlier computation was avoidable.
