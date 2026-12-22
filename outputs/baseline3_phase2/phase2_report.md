# Baseline 3 Phase 2: grouped blend

Baseline 2 is blended with the Phase 1 clean-only fine-tuned DeBERTa model. The 37 zero-label training clips are excluded from the clean DeBERTa expert. For each of 15 outer repeated pseudo-speaker folds, a convex blend weight is selected by inner 4-fold GroupKFold using test-duration-shift-weighted RMSE; an affine calibrator is fit on outer meta-training OOF predictions. Base expert predictions are frozen OOF inputs and are not refit inside meta CV. Predictions are clipped to [0, 5].

- Chosen DeBERTa weight: median outer choice = 0.47; mean 0.468, range 0.43–0.51.
- Baseline 2 pooled outer clean OOF: RMSE 0.5676, Pearson 0.8286, test-mix weighted RMSE 0.5913.
- Blend pooled outer: RMSE 0.5265, Pearson 0.8546, test-mix weighted RMSE 0.5347.
- Mean fold RMSE: Baseline 2 0.5653, blend 0.5255; better in 14/15 folds.
- Paired fold RMSE gain (Baseline 2 minus blend) 0.0398; bootstrap 95% CI [0.0255, 0.0513].
- Full-data calibrator: slope 1.07797, intercept -0.27191.
- Submission validation: 216 rows in test.csv order, finite labels within [1.8232, 5.0000].

Candidate: `outputs/baseline3_phase2/submission.csv`. Baseline 2 public score observed earlier: 0.3891. Candidate has not been submitted; leaderboard score is unknown.
