# Batch Anomaly Audit Report

*Run `20261130-000522-run3` · agent model `gemini-flash-lite-latest` · threshold 206.9 (90th percentile of training-digit scores)*

**Flagged 21 of 200 images (10.5% of the batch).** Counts, scores and the table below are written by code, not by the model.

## Agent's note

Out of 200 incoming images in the batch, 21 images exceeded the reconstruction error threshold of 206.9 (90th percentile on training digits). These 21 images are flagged as anomalies representing digits the VAE never saw during training.

## Flagged images and evidence

| image id | score, decode(mu) | above threshold | sampled-z mean ± std | share of samples above |
|---|---|---|---|---|
| 11 | 213.0 | yes | not rescored | – |
| 12 | 213.6 | yes | not rescored | – |
| 19 | 229.5 | yes | not rescored | – |
| 24 | 208.1 | yes | not rescored | – |
| 31 | 215.2 | yes | not rescored | – |
| 32 | 322.3 | yes | not rescored | – |
| 42 | 226.9 | yes | not rescored | – |
| 70 | 209.7 | yes | not rescored | – |
| 78 | 306.6 | yes | not rescored | – |
| 95 | 233.2 | yes | not rescored | – |
| 96 | 258.9 | yes | not rescored | – |
| 122 | 215.4 | yes | not rescored | – |
| 125 | 219.0 | yes | not rescored | – |
| 130 | 234.3 | yes | not rescored | – |
| 151 | 221.8 | yes | not rescored | – |
| 152 | 278.9 | yes | not rescored | – |
| 158 | 224.6 | yes | not rescored | – |
| 171 | 222.3 | yes | not rescored | – |
| 176 | 216.5 | yes | not rescored | – |
| 191 | 233.1 | yes | not rescored | – |
| 195 | 331.0 | yes | not rescored | – |

## Figures

![sheet_1.png](sheet_1.png)
