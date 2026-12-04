# Evidence and Acceptance

A PlantArena result counts only when someone other than its author can check it. The
rules are in [CONTRIBUTING](https://github.com/infinitywings/plantarena/blob/main/CONTRIBUTING.md),
the "Working rules" section of the [ROADMAP](https://github.com/infinitywings/plantarena/blob/main/ROADMAP.md#working-rules)
and the evidence policy of the
[goal document](https://github.com/infinitywings/plantarena/blob/main/docs/GOAL_TESTBED_CLOSED_LOOP_V1_EN.md#evidence-and-experiment-policy).
This page is a summary.

## The life of a result

1. **Declare.** The plan, the pass criteria and the source hashes are written down and
   committed before any code or data for that run. The report says so at the top.
2. **Run fresh.** The run writes a new output directory. Runners refuse to overwrite
   an earlier one.
3. **Replay.** An offline replay reference re-executes the commands the run consumed,
   as a comparison anchor.
4. **Read.** Independent readers recompute balances, protection logic and custody from
   the raw rows and judge the criteria.
5. **Report.** The result goes into the plan's report under
   [`docs/scenarios`](https://github.com/infinitywings/plantarena/tree/main/docs/scenarios),
   with a dated entry in [PROGRESS](https://github.com/infinitywings/plantarena/blob/main/docs/PROGRESS.md).

## Preregistration

Plans, criteria and source hashes are frozen before a gate run, in the report and in
the project's research-knowledge record
([RKA_PROJECT](https://github.com/infinitywings/plantarena/blob/main/docs/RKA_PROJECT.md)).
Pass/fail thresholds cannot be tuned after results are seen.

## Tiered acceptance

Rigor matches what a result is used for (from 3 December 2026):

- **Tier A, gate evidence.** Used when a gate G0 to G7 closes. Runs are preregistered,
  long, native and fresh, and read by independent readers. A gate's long run exercises
  the sub-phase behaviours together, so it re-checks every Tier B result.
- **Tier B, sub-phase engineering.** Used for items such as S0-x or single S2 cases.
  The work is declared first; the native run is the shortest one that shows the
  behaviour.
  - **Reader-only faults.** If physics and control ran as declared and only a reader
    was wrong, the fix is a declared reader revision and a re-read of the stored run.
    The physics is not rerun.
  - **Thresholds.** Pass/fail covers only what later gates and the study rely on.
    Finer quantities are reported, not judged.
- **Reader rehearsal.** Before any native run longer than 30 minutes, every reader runs
  on a short smoke run of the same configuration.

## Preserved failures and declared revisions

- Every failed or interrupted run is kept beside the revision that followed it.
- A change to a frozen plan is a new, declared version with a fresh run. A finished run
  is never edited.
- New physics, control or campaign versions get new data identities. Results from
  changed versions are not pooled unless equivalence is qualified.
- Null effects, unresolved outcomes and censored recoveries are reported, not dropped.

## Independent readers

Readers are scripts in [`setup`](https://github.com/infinitywings/plantarena/tree/main/setup)
named `audit_*.py` and `check_*.py`. They read raw rows, not the controller's own
summary, and they never repair the controller. A reader can itself be wrong; its fix is
a declared reader revision.

## Evidence folders

Raw outputs stay outside Git. Each plan keeps a small, portable copy of its evidence
under [`docs/evidence`](https://github.com/infinitywings/plantarena/tree/main/docs/evidence),
one folder per plan and date. A typical folder holds:

- the exact launch scripts (`launch_*.sh` or `launch_*.ps1`) and their logs;
- reader readbacks (`*_readback.json`) and result summaries;
- source hashes of the code that ran (`source_sha256.txt`);
- regression re-reads after a reader revision.

Example: [`docs/evidence/rq-hfix-20261130`](https://github.com/infinitywings/plantarena/tree/main/docs/evidence/rq-hfix-20261130),
the wet requalification on the revised plant, with its report
[WET_HFIX_REQUALIFY](https://github.com/infinitywings/plantarena/blob/main/docs/scenarios/WET_HFIX_REQUALIFY_20261130_EN.md).

## Detector and attack evaluation

[EVAL_PROTOCOL](https://github.com/infinitywings/plantarena/blob/main/docs/EVAL_PROTOCOL.md)
states how attacker-versus-detector results are made defensible: the claims the
benchmark must support, the capability axes, false-alarm budgets, disjoint seed sets,
metrics, baselines and validation checks. Its first instance was the earlier two-tank
benchmark, so check its status marks before relying on a specific rule.
