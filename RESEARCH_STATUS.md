# Research Status

**Status: Research frozen — manuscript under review**  
**Last updated: 28 November 2026**

## 1. Project scope

This repository contains the implementation, evaluation artifacts, and manuscript for **Tri-Level Hybrid DDQN-ALNS**, a learning-augmented Adaptive Large Neighborhood Search framework for the Vehicle Routing Problem with Time Windows (VRPTW).

The research investigates whether online learned control inside ALNS provides measurable benefits under equal wall-clock budgets, compared with established heuristic and neural routing baselines.

## 2. Current research status

The main evaluation and its associated analysis are complete. The manuscript reports the November 2026 wall-clock rerun, using 10, 60, and 300-second budgets across 74 Solomon and Gehring–Homberger instances.

At 300 seconds, the proposed configuration did not differ detectably in fleet size from ALNS-Base, PyVRP-ILS, or NeuroLKH-adapted. The factorial ablation also did not establish a benefit of the learned components at that budget.

A separate Micro-DDQN test at 60 seconds found a detectable fleet-size improvement in the bare configuration, but not in the full configuration. This result is limited to the tested instances, configurations, and budget. The test was designed after an exploratory pattern had been observed, as disclosed in the manuscript and its protocol.

The 900-second stage was started but not completed. No result from that stage is reported.

## 3. Evidence and reproducibility

The repository includes compact records for:

- The November 2026 wall-clock rerun: `results/rerun_records_20261102/`
- The Micro-DDQN test: `results/micro_replication_records_20261110/`

Each record directory contains a `PUBLISHED.md` describing its contents and limitations.

The analysis scripts can recompute the reported statistics from the committed compact records. Full per-cell outputs, including routes, trajectories, supervisor receipts, and logs, are not committed because of their size. They are available from the authors on request.

See [`docs/evidence_index.md`](docs/evidence_index.md) for the evidence map, reproduction instructions, and limitations of the available audits.

## 4. Withdrawn results

Earlier fixed-iteration comparisons and associated superiority claims were withdrawn because equal iteration counts do not guarantee equal computing time.

Those historical files remain in the repository for traceability. They are not evidence for the revised manuscript's conclusions and should not be cited as current results.

## 5. Research freeze and maintenance policy

While the manuscript is under review:

- The submitted solver implementation, evaluation records, and analysis artifacts are treated as frozen research evidence.
- No algorithm, training, benchmark, or statistical-analysis changes will be made merely to improve reported results.
- No new experiments will be used to silently replace or strengthen the submitted headline findings.
- Documentation corrections and repository organization may proceed, provided they do not alter research evidence.
- Any discovered issue affecting validity or reproducibility will be documented explicitly rather than silently patched.
- Review-driven scientific changes will be made in a separately documented revision, preserving the submitted version and its evidence.

## 6. Interpretation

The reported findings apply only to the tested implementations, instances, configurations, baselines, seeds, and time budgets.

They do not establish general superiority of DDQN-ALNS, optimality, or a general benefit from learned control in ALNS. The repository preserves both positive and negative findings so that readers can inspect the evidence and its limitations.
