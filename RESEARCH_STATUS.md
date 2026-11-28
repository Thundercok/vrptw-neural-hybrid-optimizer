# Research Status

**Research status: Frozen**  
**Manuscript status: Under review (author-reported; repository evidence alone does not verify the journal portal status)**  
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

## 5. Manuscript provenance

The repository retains both the original submitted LaTeX source and the revised manuscript source:

- Original submitted source: `docs/manuscript_submitted.tex` (Git blob SHA `b4ba004c54ef5fb3cd3e53794d1b199a1e249472`).
- Revised source: `docs/manuscript.tex` (Git blob SHA `43a3f74492abd919f3925a74cd18af7d81b53a33`).
- Current manuscript PDF: `docs/manuscript.pdf` (Git blob SHA `7d5203de9afb35fafff55b7651d3edf1adb567a4`).
- Highlighted LaTeX diff: `docs/manuscript_highlight.tex`; its header identifies the original source as dated 1 November 2026 and the revised source as dated 14 November 2026.

The revised source and PDF were last changed together in commit `989db71e834bc55092fed98a89d3444a283b21c7` (13 November 2026). That commit states that both PDFs were rebuilt and were 18 pages. A comparison from that commit to the current `main` head (`f678c98acdd3e48dbca7fda011db8a2c38945703`) shows no later changes to either manuscript artifact.

This establishes Git-level provenance and that the PDF and source were co-updated. It does **not** establish a byte-for-byte or visual PDF-to-LaTeX comparison: the connected repository reader could retrieve the PDF's Git blob SHA but not its binary contents. The exact file submitted through the journal portal should therefore be checked against the retained submission package or portal receipt before making a stronger claim.

## 6. Research freeze and maintenance policy

While the manuscript is under review:

- The submitted solver implementation, evaluation records, and analysis artifacts are treated as frozen research evidence.
- No algorithm, training, benchmark, or statistical-analysis changes will be made merely to improve reported results.
- No new experiments will be used to silently replace or strengthen the submitted headline findings.
- Documentation corrections and repository organization may proceed, provided they do not alter research evidence.
- Any discovered issue affecting validity or reproducibility will be documented explicitly rather than silently patched.
- Review-driven scientific changes will be made in a separately documented revision, preserving the submitted version and its evidence.

## 7. Interpretation

The reported findings apply only to the tested implementations, instances, configurations, baselines, seeds, and time budgets.

They do not establish general superiority of DDQN-ALNS, optimality, or a general benefit from learned control in ALNS. The repository preserves both positive and negative findings so that readers can inspect the evidence and its limitations.
