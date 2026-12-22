# Baseline 3 Phase 1 report (auto-generated)

- Model: `microsoft/deberta-v3-base`, loss `huber`, max_length `336`, frozen HP `{'lr': 2e-05, 'epochs': 5, 'batch': 8, 'warmup': 0.1, 'weight_decay': 0.01}`.
- Cache repair: train/audio_306.wav: repaired_deberta; train/audio_306.wav: ok; train/audio_709.wav: repaired_deberta; train/audio_709.wav: ok; test/audio_81.wav: ok; roberta: excluded
- Completeness gate: PASSED (roberta excluded by design).

## Metrics (grouped OOF, frozen manifest)
- all_769_clip_avg: {"n": 769, "rmse": 0.920273812124569, "pearson": 0.6757874157379233, "exploratory_composite": 0.6222431981933229}
- all_769_pooled: {"n": 2307, "rmse": 0.9377168608529484, "pearson": 0.6630940047250379, "exploratory_composite": 0.6373114280639552}
- clean_732_clip_avg: {"n": 732, "rmse": 0.6760846550140274, "pearson": 0.757529414886461, "exploratory_composite": 0.4592776200637832}
- all_769_test_mix_weighted: {"n": 769, "weighted_rmse": 0.7796961745608896, "weighted_pearson": 0.7204035006425189, "exploratory_composite": 0.5296463369591853}
- bucket_short: <40s: {"n": 30, "rmse": 0.9309741794476792, "pearson": 0.44720629399480705, "exploratory_composite": 0.7418839427264361}
- bucket_middle: 40-<55s: {"n": 167, "rmse": 0.6621529761783573, "pearson": 0.7629989631074577, "exploratory_composite": 0.4495770065354498}
- bucket_long: >=55s: {"n": 572, "rmse": 0.9824038654805816, "pearson": 0.6605374306236377, "exploratory_composite": 0.6609332174284719}
- mean_prediction_baseline: {"n": 769, "rmse": 1.2381936808002134, "pearson": null}

## Fold comparisons (positive delta = we beat the reference on that fold)
- vs_frozen_deberta_svr: mean delta 0.0799, 15/15 folds better, 95% CI 0.0671..0.0964, excludes-zero=True -> STABLE GAIN
- vs_baseline2_stack: mean delta -0.3713, 0/15 folds better, 95% CI -0.4376..-0.3080, excludes-zero=True -> no stable gain

## Ablation (clean 732, clip-averaged)
- main: {'rmse': 0.6760846550140274, 'pearson': 0.757529414886461}
- clean-only: {'rmse': 0.5972396896484883, 'pearson': 0.808289763978529}

## In-sample training RMSE (IN-SAMPLE ONLY): all 769 = 0.4554, clean 732 = 0.2566

## Next
- Phase 2: nested grouped stack selection over cached expert OOF/test predictions; the fine-tuned DeBERTa expert is a candidate only if nested CV and the test-mix-weighted metric support it.