# Gates and Roadmap

Four things describe where PlantArena is going. Each has one job.

| Source | What it holds |
|---|---|
| [Goal document](https://github.com/infinitywings/plantarena/blob/main/docs/GOAL_TESTBED_CLOSED_LOOP_V1_EN.md) | The definition of "complete": gates G0 to G7, each with the result and the evidence it needs. It also lists the known design issues and the evidence policy. |
| [ROADMAP](https://github.com/infinitywings/plantarena/blob/main/ROADMAP.md) | The short public view: the current goal, its work items, gate status and the phases at a glance. |
| [PLAN_NEXT_STEPS](https://github.com/infinitywings/plantarena/blob/main/docs/PLAN_NEXT_STEPS_20261109_EN.md) | The full ordered plan. Each step has its preregistered gate, criteria, revisions and result. |
| [PROGRESS](https://github.com/infinitywings/plantarena/blob/main/docs/PROGRESS.md) | The dated log of results, newest first. |

For current status, read the ROADMAP. This wiki does not repeat it.

## Gates

A gate is a required result with stated evidence. The project is complete only when
all eight gates pass. Gates G0 to G3 come before sustained whole-plant qualification.
Detector training and attack comparisons start only after G7. A failed or interrupted
numerical run is inconclusive; it is never counted as a success or a zero effect.

See [Home](Home) for one line per gate.

## Goals and milestones

- **Goals.** The ROADMAP sets one goal at a time. A goal names the gates it must close,
  for example "design freeze (G0)" or "qualified whole-plant operation". Earlier goals
  stay on the ROADMAP with their results.
- **ROADMAP work items.** Inside a goal, the ROADMAP lists numbered items (M1, M2, ...)
  in the order they run. Each item links to its declaration and report.
- **GitHub milestones.** There is one
  [GitHub milestone](https://github.com/infinitywings/plantarena/milestones) per gate.
  Work items are tracked as [issues](https://github.com/infinitywings/plantarena/issues)
  under the milestone of the gate they serve.

## Plan phases

PLAN_NEXT_STEPS orders the work in phases:

- **R:** dry-chain control through the PLC and ROS 2.
- **C:** wet and dry chains on one clock (completes G3).
- **Q:** exploratory stress tests. These are not gate evidence.
- **S:** design resolutions (S0), sustained operation (S1, G4), and faults and
  recovery (S2, G5).
- **G:** interfaces and the release package (G6, G7).
- **L:** reproduction on a Linux host with an NVIDIA GPU.

## After the gates

The first study asks whether tester agents can find and substantiate blind spots of a
frozen defence on the whole plant, and what process knowledge and feedback add over
strong non-AI baselines. See
[plan section 5b](https://github.com/infinitywings/plantarena/blob/main/docs/PLAN_NEXT_STEPS_20261109_EN.md#5b-after-g7-the-first-study-tester-agents-and-defence-blind-spots)
and the [literature survey](https://github.com/infinitywings/plantarena/blob/main/docs/LITERATURE.md).

## How to follow along

1. Read the ROADMAP's current goal.
2. Open the linked declaration or report for the item you care about.
3. Check its GitHub issue and milestone for discussion.
4. Look up the dated entry in PROGRESS for the latest result.
