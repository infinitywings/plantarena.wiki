# Architecture

PlantArena has a testbed boundary. Inside it are the plant, its control and its
clock. Outside it are the experiment runner, the detectors and testers under
evaluation, fault profiles and the readers that judge each run. Material crosses the
boundary in two places only: empty containers enter at the filler, and finished
packages leave from the last outbound dock zone.

The [README architecture section](https://github.com/infinitywings/plantarena/blob/main/README.md#architecture)
has the overview figure and a component table. The
[material chain](https://github.com/infinitywings/plantarena/blob/main/docs/figures/material_chain.svg)
and the [experiment workflow](https://github.com/infinitywings/plantarena/blob/main/docs/figures/workflow.svg)
have their own figures.

## Wet process (OpenModelica, native FMU)

The wet plant holds the finite supplies, two mix and reactor lines, shared hot and
cold utilities, CIP, the buffer and gravity dosing. It is written in Modelica and
compiled by OpenModelica 1.27.1 with the Modelica Standard Library and Buildings 14.
A native owner process runs the compiled model and exposes typed inputs and outputs
to the rest of the plant through a hash-bound input bridge.

- Modelica sources: [`models/materialflow`](https://github.com/infinitywings/plantarena/tree/main/models/materialflow)
- Native owner, clock and input bridge: [`sim/processnet`](https://github.com/infinitywings/plantarena/tree/main/sim/processnet)
- Wet-line controllers and line channels: [`sim/materialflow`](https://github.com/infinitywings/plantarena/tree/main/sim/materialflow)
- Runtime pins: [`configs/modelica`](https://github.com/infinitywings/plantarena/tree/main/configs/modelica)
- Design drawings of the wet line: [`docs/drawings`](https://github.com/infinitywings/plantarena/tree/main/docs/drawings)

## Dry line and robot cell (Isaac Sim and ROS 2)

The dry chain carries containers and lids from filling through capping, weighing,
accumulation, the UR10 robot, the Q502 retention fixture and GOOD/REJECT export to the
outbound dock. It runs in Isaac Sim 6.2 with PhysX contact. The UR10 follows
trajectories through ROS 2 Jazzy and ros2_control. One coupled driver,
`sim/materialflow/native_robot_cycle.py`, runs a coupled episode of the wet and dry
chains.

- Dry chain, filling, capping, transfers and receiving: [`sim/materialflow`](https://github.com/infinitywings/plantarena/tree/main/sim/materialflow)
- Robot cell: [`sim/robotcell`](https://github.com/infinitywings/plantarena/tree/main/sim/robotcell)
- Robot runtime and profiles: [`configs/robot`](https://github.com/infinitywings/plantarena/tree/main/configs/robot)
- Frozen design parameters: [`configs/design`](https://github.com/infinitywings/plantarena/tree/main/configs/design)

## PLC programs (OpenPLC, generated from ST templates)

The recipe, CIP, filling and dry-cell supervisor run as IEC 61131-3 programs on the
official OpenPLC runtime, compiled with STruC++. Programs are not hand-edited per run.
Generators in `setup/` (`gen_*_plc.py`) render the frozen Structured Text templates
(`*.st.in`) and a run manifest into a `.st` program plus its plan constants. Each
Python controller has a twin that encodes the same logic, so PLC and twin outputs can
be compared scan by scan.

- PLC programs and templates: [`plc`](https://github.com/infinitywings/plantarena/tree/main/plc)
  (for example `plc/dry_line`, `plc/robot_cell`, `plc/wet_line` and the plant programs
  `plc/plant*`)
- Generators, compilers and builders: [`setup`](https://github.com/infinitywings/plantarena/tree/main/setup)
  (`gen_*_plc.py`, `compile_*_plc.mjs`, `build_*_plc.py`)
- Toolchain setup: [INSTALL, section 3](https://github.com/infinitywings/plantarena/blob/main/docs/INSTALL.md#3-openplc-and-struc-plc-work-only)

## Clock and bridges

All participants step in lockstep on one causal clock. Typed bridges carry signals
between them (OPC UA to the native wet owner, Modbus/TCP to the PLC, Zenoh for ROS 2).
Restarts are handled by epochs, so transactions resume without loss or duplicates.
The plan's phase C describes how this was qualified.

- Code: [`sim/processnet`](https://github.com/infinitywings/plantarena/tree/main/sim/processnet),
  [`sim/materialflow`](https://github.com/infinitywings/plantarena/tree/main/sim/materialflow)
- Design and gates: [PLAN_NEXT_STEPS, phase C](https://github.com/infinitywings/plantarena/blob/main/docs/PLAN_NEXT_STEPS_20261109_EN.md#3-phase-c--wet-and-dry-chains-on-one-clock-completes-g3)

## Benchmark runner and adapters

The runner sits outside the testbed boundary. It runs campaigns, applies testers and
faults through declared action permissions, and scores outcomes with oracles. Adapters
connect it to a backend, for example the native plant or a fault profile. An LLM
tester and Random and GA search are part of this layer.

- Code: [`sim/runner`](https://github.com/infinitywings/plantarena/tree/main/sim/runner)
  and [`sim/runner/adapters`](https://github.com/infinitywings/plantarena/tree/main/sim/runner/adapters)
- Campaign and runner configuration: [`configs`](https://github.com/infinitywings/plantarena/tree/main/configs)
- Background (older two-tank work): [UNIFIED_RUNNER](https://github.com/infinitywings/plantarena/blob/main/docs/UNIFIED_RUNNER.md)

## Detectors

Detectors are plugins of the runner. GDN (ported to current PyTorch and PyG) and a
MinMax baseline are implemented. Detector training and comparisons on the whole plant
are deferred until all gates pass.

- GDN: [`sim/detectors`](https://github.com/infinitywings/plantarena/tree/main/sim/detectors)
- Detector adapters: [`sim/runner/adapters/detectors.py`](https://github.com/infinitywings/plantarena/blob/main/sim/runner/adapters/detectors.py)
- Baselines from the earlier benchmark: [`sim/bench`](https://github.com/infinitywings/plantarena/tree/main/sim/bench)

## Readers

Readers are independent scripts that recompute balances, protection logic and custody
from raw rows. They never correct the controller. They live in `setup/` as `audit_*.py`
and `check_*.py`. See [Evidence and Acceptance](Evidence-and-Acceptance).

## Older backends

`sim/twotank`, `sim/plantwide`, `sim/batchline`, `sim/mujoco`, `sim/isaac` and the
PLC-Lab/Blender models keep their own narrower evidence. They are not interchangeable
with the current chain. The
[documentation index](https://github.com/infinitywings/plantarena/blob/main/docs/README.md#historical)
lists the historical designs.
