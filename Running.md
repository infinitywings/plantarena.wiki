# Running PlantArena

This page tells you which document or script to read for each task. It does not copy
commands; those change with each plan. The exact commands of every qualified run are
kept beside its evidence.

## Prerequisites

- Windows 11 with WSL2, or Ubuntu 22.04.
- An NVIDIA RTX GPU for Isaac Sim.
- Git, [uv](https://docs.astral.sh/uv/) and Node.js (for the PLC compiler).

The full plant uses four isolated runtimes. None of them changes a system-wide
install:

| Runtime | Used for |
|---|---|
| Base Python (uv) | Unit tests and light tools |
| Analysis Python | Windows-side readers |
| OpenModelica WSL distro | The native wet plant, and the OpenPLC build and runtime |
| Isaac Sim + ROS 2 Jazzy (Pixi) | The dry chain and the UR10 |

Read the [installation guide](https://github.com/infinitywings/plantarena/blob/main/docs/INSTALL.md)
for both host types. Runtime versions are pinned in
[`configs`](https://github.com/infinitywings/plantarena/tree/main/configs). The Linux
path uses one script in
[`setup/linux`](https://github.com/infinitywings/plantarena/tree/main/setup/linux); it
has not yet been run end to end on a native Linux GPU host (plan step L1).

## First check, no simulator needed

Clone the repository, run `uv sync`, then run the material-flow unit tests as shown
in the [README quick start](https://github.com/infinitywings/plantarena/blob/main/README.md#quick-start).
Tests live in [`tests`](https://github.com/infinitywings/plantarena/tree/main/tests).

## Main entry points

Every experiment has the same four steps: a plant build, a run, an offline replay
reference of the commands the run consumed, and an independent reader.
[RUNNING](https://github.com/infinitywings/plantarena/blob/main/docs/RUNNING.md) shows
them with examples. In short:

| Task | Start from |
|---|---|
| Build the native wet plant | `setup/build_native_io_bounded.py` |
| Run a recipe with the Python controller | `setup/run_native_recipe.py` |
| Run the same plant under the IEC PLC | `setup/run_native_plc_recipe.py` |
| Drive protection trips | `setup/run_native_trip_driver.py` |
| Run several native jobs at once | `setup/run_native_pool.py` |
| Build a replay reference | `setup/make_replay_reference.py` |
| Read a wet run | `setup/audit_native_line_filling.py` and the other `audit_*.py` readers |
| Run the coupled wet and dry cycle in Isaac | `sim/materialflow/native_robot_cycle.py` (see its report for the admission artifacts it needs) |
| Generate and build a PLC program | `setup/gen_*_plc.py`, `setup/compile_*_plc.mjs`, `setup/build_*_plc.py` |

All scripts are in [`setup`](https://github.com/infinitywings/plantarena/tree/main/setup).
For a full, real sequence, open a `launch_*` script in an evidence folder, for example
[`docs/evidence/rq-hfix-20261130`](https://github.com/infinitywings/plantarena/tree/main/docs/evidence/rq-hfix-20261130).

## Single-instance resources and the runtime lock

Some resources can serve only one run at a time on a machine:

- the OpenPLC control socket (one `plc_main` per WSL distro);
- the native wet owner's fixed OPC UA endpoint;
- the single Isaac Sim / ROS 2 instance (it uses a fixed local Zenoh port and ROS
  domain).

Overlapping launchers have cost runs before. Every acceptance or campaign launcher
that uses any of these resources therefore holds the runtime lock for its whole run.
[`setup/runtime_lock.ps1`](https://github.com/infinitywings/plantarena/blob/main/setup/runtime_lock.ps1)
provides `Enter-RuntimeLock` and `Exit-RuntimeLock`. The lock is an exclusive file
handle under the main checkout's `outputs/`, shared by all worktrees. The operating
system releases it when the holder exits or crashes, so no stale lock survives.

Further rules from [CONTRIBUTING](https://github.com/infinitywings/plantarena/blob/main/CONTRIBUTING.md):

- Run one native OpenModelica owner per step, one Isaac/ROS instance and one OpenPLC
  runtime per distro.
- Never kill every Python or WSL process to clean up.
- Every run writes a new directory under `outputs/`; runners refuse to overwrite one.
- For parallel native wet runs, give each owner its own OPC UA port, as
  `run_native_pool.py` does.

## Outputs and what Git holds

Raw outputs, logs, credentials, runtime installs and large recordings are not in Git.
Git holds source, configuration, reports and small evidence copies under
[`docs/evidence`](https://github.com/infinitywings/plantarena/tree/main/docs/evidence).
See [INSTALL, local configuration and evidence](https://github.com/infinitywings/plantarena/blob/main/docs/INSTALL.md#local-configuration-and-evidence).

## Older deployment notes

[DEPLOY](https://github.com/infinitywings/plantarena/blob/main/docs/DEPLOY.md) is a
historical guide (in Chinese, October 2026) for moving the earlier PLC-Lab, Blender and
Isaac Lab toolchain to another machine. It uses `setup/bootstrap.ps1`,
`setup/verify.ps1` and `setup/make_package.ps1`. It does not describe the current
plant; use INSTALL and RUNNING instead.
