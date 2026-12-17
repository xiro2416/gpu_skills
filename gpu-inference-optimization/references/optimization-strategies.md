# Choose a remedy from evidence

Pick the change most likely to improve the user's metric within budget. Estimate the exposed cost, how often it occurs, and what replaces it. For throughput, include work on the saturated resource even when other stages hide its latency.

## Locate the limit

| Finding | Discriminating check | Candidate change |
|---|---|---|
| Idle device, no eligible work | Follow the next input through its prerequisites | Prepare independent inputs earlier or report a workload limit |
| Idle device, work ready | Find the oldest ready item and the resource it waits for | Shorten submission, isolate control work or release a held resource |
| Busy device, little useful output | Compare issued work with accepted output and bytes per result | Consolidate compatible work, reuse state or prune invalidated operations |
| Large prompts delay streaming | Check whether a long visit crosses a real delivery deadline | Bound prompt work per visit or separate prefill and decode scheduling |
| More workers raise power but reduce completions | Compare per-stage progress, memory traffic and downstream queues | Redistribute work or limit competing execution |
| Faster component, unchanged tail | Check affected requests, overlap and the next limiting dependency | Retain the component evidence and retarget the exposed cost |

## Diagnose small batches

Compare these quantities at the same dispatch boundary.

1. Connected clients and outstanding requests.
2. Requests eligible now, then those compatible with the selected operation.
3. Admitted state, free execution slots and the scheduler's work budget.
4. Selected users, actual tokens or positions, physical graph shape and padding.
5. Accepted output, verified proposals and retired work.

A 16-position graph can serve five users with nine real queries and seven padding positions. If four queries are speculative and three are accepted, eight positions advance the users. The graph width, request count and useful progress answer different questions.

When ready work exceeds admission capacity, inspect lease duration and memory headroom. When admitted work exceeds selected work, inspect compatibility, priority, fairness and batch limits. When all eligible users are selected, check earlier dependencies and how much useful work each could safely contribute. A deeper prompt can displace a deadline-sensitive decode.

## Compare the available choices

Measure cost per step and per useful unit over observed shapes. Include preparation, device work, retirement and memory. Inspect how often each shape occurs and whether larger batches could form within the latency budget. Tune execution buckets and scheduling together.

Use established runtime designs as sources of mechanisms. For example, investigate persistent batch state in vLLM when metadata reconstruction dominates, or overlap scheduling in SGLang when submission trails execution. Check the installed implementation and its ownership assumptions before adoption.
