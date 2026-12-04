# Glossary

Short definitions of terms used across the PlantArena documents. Each entry points to
the document where the term is defined or used most. Where a document gives a more
precise definition, that document wins.

## Process and evidence

- **Gate (G0 to G7).** A required result with stated evidence. The testbed is complete
  only when all eight pass.
  [Goal](https://github.com/infinitywings/plantarena/blob/main/docs/GOAL_TESTBED_CLOSED_LOOP_V1_EN.md#completion-gates)
- **Goal.** The ROADMAP's current target, naming the gates it must close.
  [ROADMAP](https://github.com/infinitywings/plantarena/blob/main/ROADMAP.md)
- **Milestone.** A GitHub milestone; there is one per gate. Inside a goal, the ROADMAP
  also numbers its work items M1, M2, and so on.
  [Milestones](https://github.com/infinitywings/plantarena/milestones)
- **Phase (R, C, Q, S, G, L).** A block of the plan: dry control, one clock, stress
  tests, sustained operation and faults, interfaces and release, Linux replication.
  [PLAN_NEXT_STEPS](https://github.com/infinitywings/plantarena/blob/main/docs/PLAN_NEXT_STEPS_20261109_EN.md)
- **Preregistration (declaration).** Writing down a plan, its criteria and source
  hashes, and committing them, before any code or data for that run.
  [CONTRIBUTING](https://github.com/infinitywings/plantarena/blob/main/CONTRIBUTING.md)
- **Tier A.** Gate evidence: preregistered, long, native, fresh runs read by
  independent readers.
  [ROADMAP, working rules](https://github.com/infinitywings/plantarena/blob/main/ROADMAP.md#working-rules)
- **Tier B.** Sub-phase engineering: declared first, then the shortest native run that
  shows the behaviour. Reader-only faults are fixed by re-reading the stored run.
  [ROADMAP, working rules](https://github.com/infinitywings/plantarena/blob/main/ROADMAP.md#working-rules)
- **Reader.** An independent script (`setup/audit_*.py`, `setup/check_*.py`) that
  recomputes balances, protection logic and custody from raw rows. It never corrects
  the controller.
  [CONTRIBUTING](https://github.com/infinitywings/plantarena/blob/main/CONTRIBUTING.md)
- **Reader rehearsal.** Running every reader on a short smoke run of the same
  configuration before a native run longer than 30 minutes.
  [ROADMAP, working rules](https://github.com/infinitywings/plantarena/blob/main/ROADMAP.md#working-rules)
- **Smoke run.** A short run of a configuration, used to rehearse readers and find
  defects before a long run.
  [ROADMAP](https://github.com/infinitywings/plantarena/blob/main/ROADMAP.md)
- **Revision.** A declared new version of a frozen plan, build or reader. It gets a
  fresh run (or, for a reader-only fault, a re-read). The failed version is kept.
  [CONTRIBUTING](https://github.com/infinitywings/plantarena/blob/main/CONTRIBUTING.md)
- **Replay reference.** An offline re-execution of the commands a run consumed, used
  as a comparison anchor by the readers.
  [RUNNING](https://github.com/infinitywings/plantarena/blob/main/docs/RUNNING.md)
- **Identity and chain.** The recorded identity of an earlier qualified run or program,
  including a hash chain over its transactions. A later PLC change must replay earlier
  identities (for example R4-P1, C2-P1, C3-P1) with zero differences.
  [W1 report](https://github.com/infinitywings/plantarena/blob/main/docs/scenarios/S1_W1_PLC_PARITY_20261203_EN.md)
- **Evidence folder.** A small, portable copy of a plan's launch scripts, readbacks and
  source hashes under `docs/evidence/<plan>-<date>/`.
  [docs/evidence](https://github.com/infinitywings/plantarena/tree/main/docs/evidence)
- **Native run.** A run of the real coupled backends (OpenModelica owner, Isaac Sim
  contact physics). Event-service results do not certify native contacts.
  [Goal](https://github.com/infinitywings/plantarena/blob/main/docs/GOAL_TESTBED_CLOSED_LOOP_V1_EN.md#evidence-and-experiment-policy)
- **RKA.** The research-knowledge project that holds decisions, plans and hashes.
  [RKA_PROJECT](https://github.com/infinitywings/plantarena/blob/main/docs/RKA_PROJECT.md)

## Plan steps and gates

- **S0.** Resolution of the goal's six open design issues and the plan-H plant
  findings, before the design freeze (G0).
  [Plan, phase S](https://github.com/infinitywings/plantarena/blob/main/docs/PLAN_NEXT_STEPS_20261109_EN.md#4-phase-s--sustained-operation-faults-and-recovery-g4-g5)
- **S1.** Sustained operation campaigns on both lines, with CIP, a recipe change, a
  planned stop and a restart, without state reset (G4).
  [S1 prerequisites](https://github.com/infinitywings/plantarena/blob/main/docs/scenarios/S1_PREREQUISITES_DECLARATION_20261203_EN.md)
- **S2.** The fault matrix with matched references: blockage, utility or CIP loss, no
  container, bad closure, jam or drop, false ready, lost receipt, full stocks (G5).
  [ROADMAP](https://github.com/infinitywings/plantarena/blob/main/ROADMAP.md)
- **Gate C.** The phase-C gate: a dual-line campaign with one causal trace, signal and
  layer maps and command-to-physical-response witnesses. It is the G3 evidence.
  [Gate C report](https://github.com/infinitywings/plantarena/blob/main/docs/scenarios/PLANT_DUAL_LINE_GATE_C_20261119_EN.md)
- **F1.** The coupled driver's admission of the native wet line: the build must have
  passed a preregistered native production-and-filling run read by
  `audit_native_line_filling.py`. The driver pins the line sources to that run.
  [F1-RH report](https://github.com/infinitywings/plantarena/blob/main/docs/scenarios/S1_F1_RELEASE_HOLD_20261204_EN.md),
  [original F1 plan](https://github.com/infinitywings/plantarena/blob/main/docs/scenarios/WET_NATIVE_FILLING_F1_20261103_EN.md)
- **H-fix.** Two wet-plant fixes found in plan H: a mix-low switch with hysteresis on
  the combined mix inventory, and an isolating recirculation valve. The fixed plant is
  selected as `SLT-HFIX`.
  [H-fix declaration](https://github.com/infinitywings/plantarena/blob/main/docs/scenarios/WET_HFIX_DECLARATION_20261130_EN.md)
- **SLM-2b.** The adopted single and dual wet filling-line plant used for the G1
  qualification runs before the H-fix.
  [Docs index, reports by gate](https://github.com/infinitywings/plantarena/blob/main/docs/README.md#reports-by-gate)
- **STAG-OPEN.** An open G1 issue: a transfer line left open at stagnation is
  numerically fragile.
  [Issue #4](https://github.com/infinitywings/plantarena/issues/4)
- **Q phase (Q1, Q2).** Exploratory stress tests on the qualified slice: single
  bounded faults (Q1) and adversarial search (Q2). They are not gate evidence.
  [ROADMAP, phases](https://github.com/infinitywings/plantarena/blob/main/ROADMAP.md#phases)

## Plant and control

- **Testbed boundary.** The line between the plant, its control and clock (inside) and
  the runner, detectors, testers, faults and readers (outside).
  [README](https://github.com/infinitywings/plantarena/blob/main/README.md#architecture)
- **Boundary sink (boundary collection).** The last outbound dock zone. A body that has
  rested there for 60 s is recorded as shipped and leaves the model, as the external
  customer's collection.
  [S0-1 report](https://github.com/infinitywings/plantarena/blob/main/docs/scenarios/S0_1_BOUNDARY_SINK_20261201_EN.md)
- **`dock_full`.** The refusal a route's dock gives when all its storage zones hold a
  body. The back-pressure propagates upstream instead of discarding anything.
  [W1 report](https://github.com/infinitywings/plantarena/blob/main/docs/scenarios/S1_W1_PLC_PARITY_20261203_EN.md)
- **Boundary supply.** External actors that replenish finite stocks at the boundary:
  container ingress (new empty bodies with new identities) and lid magazine refill.
  They sit outside every controller.
  [W2 report](https://github.com/infinitywings/plantarena/blob/main/docs/scenarios/S1_W2_BOUNDARY_SUPPLY_20261203_EN.md)
- **Release hold.** A wet-line mode in which a later batch waits at the cool-to-release
  step until the receiver has drained, so batches do not mix in the receiver.
  [W3b report](https://github.com/infinitywings/plantarena/blob/main/docs/scenarios/S1_W3B_PER_BATCH_JOIN_20261204_EN.md)
- **Twin.** The Python controller that encodes the same logic as a PLC program, for
  example `sim/materialflow/dry_plc.py` for the dry-line PLC.
  [W1 report](https://github.com/infinitywings/plantarena/blob/main/docs/scenarios/S1_W1_PLC_PARITY_20261203_EN.md)
- **Twin witness and twin parity.** The twin is fed the same input image as the PLC;
  its encoded outputs must equal the PLC's on every scan. Parity means zero PLC/twin
  differences.
  [Plan, phase R](https://github.com/infinitywings/plantarena/blob/main/docs/PLAN_NEXT_STEPS_20261109_EN.md#2-sub-phase-r--dry-chain-control-through-plc-and-ros2)
- **Epoch.** The restart counter that lets transactions resume after a participant
  restarts, without loss or duplicates (plan step C3).
  [C3 report](https://github.com/infinitywings/plantarena/blob/main/docs/scenarios/PLANT_RESTART_GATE_C3_20261117_EN.md)
- **CIP.** Clean-in-place: the cleaning sequence of the wet lines, with finite
  resources and its own waste path.
  [Goal](https://github.com/infinitywings/plantarena/blob/main/docs/GOAL_TESTBED_CLOSED_LOOP_V1_EN.md)
- **Q502.** The mechanical retention fixture on which the robot places a container so
  the lid can be pulled for a retention check.
  [README](https://github.com/infinitywings/plantarena/blob/main/README.md)
- **Weak-closure body.** A body with a weak lid closure that must be routed to REJECT.
  Each S1 campaign includes at least one, so the REJECT route stays exercised.
  [ROADMAP](https://github.com/infinitywings/plantarena/blob/main/ROADMAP.md)
- **FAULT_HELD.** The state a reservation in flight enters on an arrival timeout. It
  keeps both the receiver slot and the item until an explicit, logged reconciliation
  based on a physical witness (S0-6).
  [S0-6 report](https://github.com/infinitywings/plantarena/blob/main/docs/scenarios/S0_6_PLC_RECONCILIATION_20261203_EN.md)
- **Runtime lock.** An exclusive file lock that every launcher using a single-instance
  resource (OpenPLC socket, native wet owner endpoint, Isaac) holds for its whole run.
  [`setup/runtime_lock.ps1`](https://github.com/infinitywings/plantarena/blob/main/setup/runtime_lock.ps1)
