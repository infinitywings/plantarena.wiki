# PlantArena wiki

PlantArena is an executable testbed for anomaly detection in cyber-physical systems.
It models a small factory as one closed loop: real plant physics, real control
software and one shared clock. Attacks and faults act on that plant, and detectors
are judged on what the plant physically does.

This wiki is a short map. The repository's documents are the source of truth; every
page here links to them. When a page and a document disagree, the document wins.

## What it is

- **A whole plant, not a toy station.** Two wet lines mix and react a liquid product,
  which is dosed into containers, capped, weighed, handled by a UR10 robot, checked
  and exported. Stocks are finite and no part is ever teleported or respawned.
- **A real control stack.** IEC 61131-3 programs run on the OpenPLC runtime, the
  robot runs through ROS 2, and independent trips protect the plant.
- **An experiment layer outside the plant.** Detectors (GDN, MinMax), testers
  (Random, GA, an LLM), faults and oracles plug in from outside the testbed boundary.

Read the [README](https://github.com/infinitywings/plantarena/blob/main/README.md)
for the full picture, including how PlantArena differs from C-Town.

## Who it is for

- Researchers who evaluate anomaly detectors or adversarial testers on industrial
  control and want harm that has a physical cause.
- Contributors who build or check parts of the plant, its controllers or its
  readers.
- Reviewers who want to trace a claim back to a preregistered plan and its raw
  evidence.

## The eight gates

PlantArena counts as complete only when all eight gates pass. Detector and tester
studies start after that. Definitions are in the
[goal document](https://github.com/infinitywings/plantarena/blob/main/docs/GOAL_TESTBED_CLOSED_LOOP_V1_EN.md).

- **G0 Process rationale.** Every station and transfer has a production purpose and a
  frozen, reviewed design.
- **G1 Wet loop.** Finite liquid sources through preparation, heating, cooling, CIP
  and filling, with closed material and energy balances.
- **G2 Discrete loop.** The same container travels from ingress through filling,
  closing, checking and robot handling to supported export.
- **G3 Control and clock.** Sensors drive real commands through PLCs, ROS 2 and
  protections on one causal clock.
- **G4 Sustained operation.** Both lines run repeated production, CIP, changeover
  and restart cycles at a stated capacity.
- **G5 Faults and recovery.** Disturbances propagate causally and every failure has a
  physical destination and a controlled recovery.
- **G6 Interfaces.** Testbed, controller, detector, evaluator, threat profile and
  knowledge are replaceable modules with separate privileges.
- **G7 Reproducible evidence.** Frozen identities, native recordings, a walkthrough
  and an independent raw-data audit.

For the current status of each gate, see the
[ROADMAP](https://github.com/infinitywings/plantarena/blob/main/ROADMAP.md).

## Start here

1. [README](https://github.com/infinitywings/plantarena/blob/main/README.md): what
   the testbed is and how it is built.
2. [Goal and gates](https://github.com/infinitywings/plantarena/blob/main/docs/GOAL_TESTBED_CLOSED_LOOP_V1_EN.md):
   what "complete" means.
3. [ROADMAP](https://github.com/infinitywings/plantarena/blob/main/ROADMAP.md): the
   current goal and the order of work.
4. [Documentation index](https://github.com/infinitywings/plantarena/blob/main/docs/README.md):
   every report by gate, and what is historical.
5. [CONTRIBUTING](https://github.com/infinitywings/plantarena/blob/main/CONTRIBUTING.md):
   the research rules.

Then, on this wiki:

- [Architecture](Architecture): the layers and where their code lives.
- [Running](Running): prerequisites and entry points.
- [Gates and Roadmap](Gates-and-Roadmap): how gates, milestones and the roadmap fit
  together.
- [Evidence and Acceptance](Evidence-and-Acceptance): how a result is accepted.
- [Glossary](Glossary): terms used across the documents.
