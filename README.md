# csye7380-a3-vae-auditor

CSYE 7380 Assignment III: VAE anomaly detector + LLM agent.

A VAE trained on MNIST without the digit 4 scores a batch of 200 test images (180 seen digits, 20 held-out 4s). A Gemini agent (`gemini-flash-lite-latest`) calls four tools (`score_batch`, `rescore_sampled`, `save_contact_sheet`, `publish_report`) and commits its audit report to this repository. Every report is written through `publish_report`: the counts, the flagged share of the batch and the per-image evidence table come from code, and the agent supplies the flagged ids and a short note.

## Reports (one folder per run)

| folder | run |
|---|---|
| [`reports/20261202-041630-run2/`](reports/20261202-041630-run2/report.md) | main run, 2(b) |
| [`reports/20261202-041638-run3/`](reports/20261202-041638-run3/report.md) | 2(c) before the fix: number check off |
| [`reports/20261202-041645-run4/`](reports/20261202-041645-run4/report.md) | 2(c) after the fix: number check on |

`run1` was the standalone tool test in 2(a). Its `publish_report` calls were all rejected by design, so it published nothing and has no folder.

Each folder holds `report.md` and the contact sheet (`sheet_1.png`) the agent saved during that run.
