<h1>
<picture>
  <source media="(max-width: 560px) and (prefers-color-scheme: dark)" srcset="docs/repository/cover-phone-dark.svg">
  <source media="(max-width: 560px)" srcset="docs/repository/cover-phone.svg">
  <source media="(prefers-color-scheme: dark)" srcset="docs/repository/cover-dark.svg">
  <img src="docs/repository/cover.svg" width="100%" alt="Simulation Design Task: Voltage-Clamp Protocol Optimization. Schematic drawing of a squared, stepped trace on a faint grid, from an open circle at the start to a solid square at the end">
</picture>
</h1>

<p align="center"><a href="TASK.md"><b>Task</b></a> · <a href="#package-status"><b>Status</b></a> · <a href="#use"><b>Run</b></a> · <a href="app/"><b>Files</b></a></p>

Design an ordered voltage-clamp protocol for a synthetic ion-channel model. Candidate protocols produce simulated currents and information metrics across four disclosed cell variants. The protocol is fixed in advance. The simulation does not support closed-loop acquisition.

<picture>
  <source media="(max-width: 560px) and (prefers-color-scheme: dark)" srcset="docs/repository/guide-phone-dark.svg">
  <source media="(max-width: 560px)" srcset="docs/repository/guide-phone.svg">
  <source media="(prefers-color-scheme: dark)" srcset="docs/repository/guide-dark.svg">
  <img src="docs/repository/guide.svg" width="100%" alt="Scope of the simulation. 4 variants, public model. 5 checks, private grader.">
</picture>

**On download.** The public model covers four simulated variants. The self-check expects a protocol file, which the starter omits.

**Task type:** Simulation-based experimental design. **Source version:** 1.0.1.

All scientific specimens, measurements and instrument conditions are synthetic. These examples are not validated biological assays or clinical decision tools.

## Contents

- `TASK.md`: scientific task and required deliverable.
- `app/`: public scientific model, documentation and disclosed practice inputs where supplied.
- `Dockerfile`: the task's original dependency environment.

## Package status

| Stage | What to expect |
|---|---|
| On download | The task, the public model and the self-check. No protocol is included, so the self-check stops with a missing-file error for `protocol.json`. |
| After you create `app/protocol.json` | The self-check prints the public scientific metrics as JSON. It does not report a pass or fail. |
| Private | The acceptance thresholds and the grader. |

## Use

Build the environment with `docker build -t virtual-lab-clamp .`.

Create `app/protocol.json` using `TASK.md`, then evaluate the public scientific metrics inside the container:

```sh
docker run --rm -v "$PWD/app":/app virtual-lab-clamp python3 /app/selfcheck.py
```

The public evaluator reports scientific metrics. Final acceptance thresholds and the grading harness are private.

## Private reference result, 2026-10-24

This result depends on private files and cannot be reproduced from this checkout.

On 2026-10-24 this published repository was run end to end: with the private reference installed in `app/`, the protocol written by the private reference optimizer in the task image passed all five grader checks (reward 1); the unchanged starter, with no protocol, scored 0. A historical clean-extraction run of the source version also passed. The reference ran locally in Docker. These results establish neither blind solver performance nor platform approval.

## Reference and verifier

The reference solution, held-out cases and grading code remain private. The public package contains only the materials intended for participants.
