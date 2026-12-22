# Current selected result: Baseline 2

## Submission

The primary `submission.csv` has been restored to **Baseline 2**, the all-row nested stack associated with the user-reported public leaderboard score of **0.3891**. The clean-only candidate scored **0.4188** on the public leaderboard and is rejected. The primary submission is exactly 216 rows in `test.csv` order, uses `filename,label`, and contains finite predictions clipped to 0–5.

- Upload: `submission.csv`
- Identical named backup: `submission_baseline2.csv`
- Clean-only degraded candidate: `submission_noise_excluded_candidate.csv`
- All-row prediction range: 1.9129–5.0000

## Baseline 2 pipeline and local validation

Baseline 2 keeps all 769 training rows, including the 37 label-zero clips. It stacks Baseline 1, WavLM-large SVR, and Whisper encoder SVR with nonnegative weights, followed by affine calibration. Full-data weights: {'baseline1': 0.29703748879353986, 'wavlm_large_svr': 0.33115025033059126, 'whisper_encoder_svr': 0.3718122608758689}; slope/intercept: {'slope': 1.1132978810321552, 'intercept': -0.36836155574236384}.

On the frozen 3-repeat, 5-fold pseudo-speaker grouped protocol, the all-row nested stack achieved pooled outer-fold RMSE **0.55888** and Pearson **0.89242**. Its in-sample training RMSE was **0.10456 across the 769 training clips**. This in-sample figure is separate from grouped validation.

## Follow-up candidates

- The 732-row clean-only model improved RMSE on the same clean validation rows across all three seeds, but its user-reported leaderboard score was 0.4188. It is not selected.
- Duration importance weighting and duration-aware calibration did not improve grouped CV, so they were also rejected.
- Best confirmed public result remains **0.3891** from Baseline 2. No further candidate has been submitted or scored.

Detailed grouped-CV comparisons remain in `nested_blend_summary.csv`, `nested_blend_pooled_metrics.csv`, `nested_blend_fold_metrics.csv`, and `nested_blend_oof_predictions.csv`. The chronological decisions are recorded in the project `decisions.md`.

## Baseline 2 error analysis

- Clip-averaged grouped OOF metrics: RMSE **0.54969**, MAE **0.41129**, Pearson **0.89627** (769 clips; each clip averages three held-out predictions). Pooled repeated OOF metrics above count all 2,307 held-out predictions.
- The largest errors show score compression: the model tends to overpredict low scores and underpredict some high scores. By target band, mean signed error was +0.4756 for scores in (1.5, 2.5] and −0.3005 for scores above 3.5.
- The worst clip-level OOF absolute error was 1.8171 (audio_633.wav, target 5.0, prediction 3.1829). The full ranked 769-clip table and segment diagnostics are in `baseline2_oof_error_analysis.csv` and `BASELINE2_FINAL_RESULTS.md`.
- These are training-set grouped OOF errors, not test-set errors. Test labels are hidden, so no test RMSE or Pearson can be computed locally.
