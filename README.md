# GPU Skills

The GPU inference optimization skill focuses on high-concurrency serving. It covers runtime scheduling, CPU–GPU synchronization and data reuse while keeping the backend's existing operators.

Start with `gpu-inference-optimization/SKILL.md`. The decision loop is in `gpu-inference-optimization/FLOWCHART.svg`.

## References

Choose a guide under `gpu-inference-optimization/references/` based on the question.

| Question | Guide |
|---|---|
| Where does performance degrade under load? | `profiling-and-diagnosis.md` |
| Which requests can run together? | `runtime-and-scheduling.md` |
| What delays the next device step or forces a batch rebuild? | `cpu-gpu-coordination.md` |
| Which inputs and results can be reused? | `computation-and-data-reuse.md` |
| Will an existing improvement help another deployment? | `optimization-transfer.md` |

## Hardware profiles

Keep `gpu_parameters/` alongside `gpu-inference-optimization/` so the skill can find the hardware profiles. See `gpu_parameters/README.md` for the RTX 6000D and 48 GiB RTX 4090 measurement conditions.
