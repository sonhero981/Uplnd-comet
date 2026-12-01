# Report & Dashboard prototypes (demo)

Simulation intent: it only holds demo prototypes. No stage of the workflow was run.

- Feature: Report & Dashboard (LMS-F003), app `ops-fe`.
- Source PRD: `../inputs/prd-report-dashboard-v1.4.md` (v1.4, approved 2026-11-26), copied from `uplnd_po_workflow/intents/261112-report-dashboard/inception/prd/prd.md`.
- Built from `aidlc/spaces/uplnd/knowledge/aidlc-design-agent/ui-kit.md` (ops-fe section, as committed in `cfafbab`).

| File | What it is |
|---|---|
| `index.html` | Every Must screen of the PRD, styled as the ops-fe kit measures it |
| `index-color.html` | The same screens with a report colour layer (Metronic 9 style: tinted KPI icons, stacked status bars, in-cell meters, Points chart) |
| `assets/` | Keenicons outline font and CSS copied from `ops-fe`, the rail logo |

Open a file in a browser (the `assets/` folder must stay next to it). The "Prototype states" panel at the bottom right lists every screen and the states to review (page loading, block loading, stale data, load error, viewer scope, Gamification off, export or save errors, empty log). Data is fake but computed with the PRD rules. GAP marks show parts the UI kit does not cover yet.
