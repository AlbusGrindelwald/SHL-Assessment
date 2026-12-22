# Final Decision Log

## Project freeze

- **Selected:** Baseline 3, a nested grouped blend of the Baseline 2 multimodal stack and a fine-tuned DeBERTa-v3-base grammar-score expert.
- **Selected file:** `submission.csv` (216 rows; test CSV order; finite, in `[0,5]`; no rounding).
- **Best user-reported leaderboard score:** 0.3515. Baseline 2 scored 0.3891; Baseline 4 scored 0.3602. The displayed leaderboard value is kept separate from internal RMSE/Pearson because the exact scalar leaderboard formula was not verified.

## Why Baseline 3 was selected

- Baseline 3 nested grouped OOF: RMSE 0.526544, Pearson 0.854567, test-duration-mix-weighted RMSE 0.534655.
- It beat the Baseline 2 reference in 14/15 outer folds. Mean fold RMSE gain was 0.039772, with paired bootstrap 95% interval `[0.025548, 0.051317]`.
- The DeBERTa weight averaged 0.468 across outer folds; the full-data affine calibrator had slope 1.077968 and intercept −0.271910.
- Its DeBERTa expert's training RMSE is 0.256557 on the 732 clean clips and 0.455426 on all 769 clips. Both values are explicitly **in-sample** and are not generalization estimates.

## Rejected alternatives

| Experiment | Evidence | Decision |
|---|---|---|
| Baseline 0 combined Ridge | OOF 0.8212 RMSE / 0.7557 Pearson; user-reported score 0.7332 | Superseded |
| Baseline 1 Whisper 3 audio Ridge + CatBoost | Random-fold OOF 0.5813 / 0.8863; score 0.4539 | Superseded; random folds differ from later grouped validation |
| Baseline 3.1 ordinal/syntax expert | Fixed mix OOF 0.6161 / 0.7943; test-mix 0.5991 / 0.7945 | Rejected; did not beat the Baseline 3 reference |
| Baseline 3.2 pairwise rank-loss expert | Best lambda 0.02: clean OOF 0.6022 / 0.8050; test-mix 0.5887 / 0.8023. The tiny blend diagnostic gain had bootstrap intervals crossing zero. | Rejected; keep Baseline 3 |
| Direct transcript/acoustic Ridge and calibration | Best combined Ridge 0.7329 / 0.6909; calibration variants slightly worsened the reference | Rejected |
| Baseline 4 revised grouping/audio experts | User-reported score 0.3602 and grouped validation failed the promotion gate | Rejected |
| Baseline 5 candidates | No candidate passed the agreed grouped validation gate | Not promoted |

## Data and evaluation rules retained

- Use 769 training clips and 216 test clips. Keep the observed 0–5 label values, including 37 zeros; the zero-label clips were excluded only from the clean-only DeBERTa expert, not removed from the Baseline 2 stack or dataset.
- Never use test labels (the CSV contains placeholders) for fitting, tuning, or selection. Build submissions in `Dataset/test.csv` order.
- Use the frozen Baseline 3 pseudo-speaker groups and repeated 5-fold grouped validation with seeds 2026–2028. Track RMSE and Pearson, and separately report test-duration-mix-weighted validation.
- Keep training RMSE labeled as in-sample. Do not claim that an internal CV gain guarantees a leaderboard gain.

Detailed project description, metrics, and retained-file map are in `README.md`.
