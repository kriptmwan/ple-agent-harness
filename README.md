# PLE Agent Harness — Physical-Engineering's Last Exam

Autonomous agent harness for the Kaggle competition
[Physical-Engineering's Last Exam](https://www.kaggle.com/competitions/physical-engineerings-last-exam/overview)
(Google Agent Harness).

- **Prize:** $400,000 total — 1st $250,000 / 2nd $100,000 / 3rd $50,000
- **Deadline:** entry + team merger + final submission all **6 Jan 2027 06:59 WIB**
  (5 Jan 2027 23:59 UTC)
- **Stage 1:** writeup (max 2,000 words, 100 pts) + working harness + dev artifacts;
  top 100 advance to Stage 2 (56 hidden tasks × 3 runs, mean ≥ 0.138 for the
  performance-cost Pareto frontier)
- **Entry:** `submission.yaml` + `serve.py` / `harness.py` + `artifacts/` (≤ 512 MiB),
  Apache-2.0/MIT, passing `kit check`

## Dev machine

Development runs in a GitHub Codespace (8-core / 32 GB) with Docker-in-Docker
enabled — the PLE kit check + eval loop need Docker (image ~17 GB, 6 CPU /
16.25 GB per slot). See `.devcontainer/devcontainer.json`.

## Status

Scaffolding only — harness + kit work not started yet.
