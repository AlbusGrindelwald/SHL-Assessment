# Baseline 2 final results and error analysis

## Metrics

- In-sample training RMSE: **0.104559** on all 769 training clips. This is in-sample only.
- Repeated grouped OOF RMSE/Pearson: **0.558877 / 0.892421** across 2307 held-out predictions.
- Per-clip averaged OOF RMSE/MAE/Pearson: **0.549693 / 0.411287 / 0.896267** across 769 clips.
- Mean signed error (prediction − target): -0.002633; positive means overprediction.

### By repeat seed

| Seed | Mean fold RMSE | Fold RMSE SD | Mean fold Pearson |
|---:|---:|---:|---:|
| 2026 | 0.559129 | 0.058263 | 0.889462 |
| 2027 | 0.551421 | 0.054650 | 0.890346 |
| 2028 | 0.560748 | 0.057409 | 0.888449 |

### By score band

| Training score band | Clips | RMSE | MAE | Pearson | Mean signed error |
|---|---:|---:|---:|---:|---:|
| label_0 | 37 | 0.3339 | 0.1456 | nan | 0.1456 |
| 0_to_1_5 | 4 | 1.0988 | 1.0181 | -0.9969 | 1.0181 |
| 1_5_to_2_5 | 181 | 0.6479 | 0.5267 | 0.0418 | 0.4756 |
| 2_5_to_3_5 | 238 | 0.4650 | 0.3665 | 0.1941 | -0.0198 |
| above_3_5 | 309 | 0.5573 | 0.4022 | 0.6741 | -0.3005 |

### By audio duration

| Duration group | Clips | RMSE | MAE | Pearson | Mean signed error |
|---|---:|---:|---:|---:|---:|
| under_45s | 60 | 0.5581 | 0.4446 | 0.8503 | -0.0220 |
| 45s_plus | 709 | 0.5490 | 0.4085 | 0.8990 | -0.0010 |
| under_55s | 197 | 0.5952 | 0.4739 | 0.8103 | 0.0449 |
| 55s_plus | 572 | 0.5331 | 0.3897 | 0.9122 | -0.0190 |

## Largest clip-level OOF errors

These rows use each clip’s mean of its three grouped out-of-fold predictions. Positive residual means overprediction; negative means underprediction. The complete 769-row table is `baseline2_oof_error_analysis.csv`.

| Filename | Target | OOF prediction | Residual | Absolute error | Duration (s) |
|---|---:|---:|---:|---:|---:|
| audio_633.wav | 5.00 | 3.183 | -1.817 | 1.817 | 60.07 |
| audio_108.wav | 1.00 | 2.734 | 1.734 | 1.734 | 45.06 |
| audio_136.wav | 3.50 | 1.799 | -1.701 | 1.701 | 45.06 |
| audio_321.wav | 2.00 | 3.679 | 1.679 | 1.679 | 60.07 |
| audio_555.wav | 5.00 | 3.373 | -1.627 | 1.627 | 60.07 |
| audio_238.wav | 4.00 | 2.423 | -1.577 | 1.577 | 27.62 |
| audio_118.wav | 4.50 | 2.954 | -1.546 | 1.546 | 45.06 |
| audio_5044.wav | 0.00 | 1.498 | 1.498 | 1.498 | 24.13 |
| audio_122.wav | 5.00 | 3.563 | -1.437 | 1.437 | 45.00 |
| audio_128.wav | 2.00 | 3.423 | 1.423 | 1.423 | 45.06 |

## Interpretation

The grouped OOF errors are the better estimate of performance on unseen clips. The in-sample RMSE is lower because the model was fit on those same labels. Larger errors should be reviewed as model misses, not assumed label errors. No equivalent test-set error can be calculated because test labels are hidden.
