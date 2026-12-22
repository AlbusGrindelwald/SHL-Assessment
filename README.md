# Grammar Scoring Engine — Final Project Record

## Final selection

**Baseline 3 is the selected approach.** Its submission received the best user-reported Kaggle score among the completed submissions: **0.3515**. Lower values ranked better in the screenshots supplied during the project. The score is a leaderboard result, not a local RMSE; the competition page names RMSE and Pearson correlation but the exact scalar score formula was not independently available.

The final 216-row file is [`submission.csv`](submission.csv). It is in `Dataset/test.csv` order, has columns `filename,label`, contains finite predictions, and has values in `[0, 5]` (observed range `1.8232`–`5.0000`). Predictions were not rounded. The same selected file is retained in [`outputs/baseline3_phase2/submission.csv`](outputs/baseline3_phase2/submission.csv).

## What the project solves

The task predicts a continuous grammar score from spoken audio. The supplied data has 769 training rows and 216 evaluation rows. The training labels retain the observed 0–5 range, including 37 zero-label clips. Evaluation labels are placeholders and were never used as targets. The supplied sample submission was not used as the row-list authority; the final file follows `Dataset/test.csv` exactly.

Some WAV durations fall outside the competition description's nominal 45–60 seconds. Clips were processed as supplied rather than cropped to the stated range. Validation used duration buckets (`<40 s`, `40–<55 s`, and `>=55 s`) because their proportions differ between train and evaluation data.

## Selected modeling approach

Baseline 3 improved the prior Baseline 2 stack by adding a fine-tuned DeBERTa text expert:

1. Whisper large-v3 transcripts provide the text input. The run uses the frozen Baseline 3 pseudo-speaker validation manifest and does not use evaluation labels.
2. A `microsoft/deberta-v3-base` encoder is fine-tuned as a continuous regression expert. The selected configuration was Huber loss, learning rate `2e-5`, five epochs, batch size 8, maximum token length 336, warmup 0.1, weight decay 0.01, and fp32 training.
3. The DeBERTa expert is trained on the 732 positive-label clips. The 37 zero-label clips are excluded from this clean-only text expert, but they remain in the all-row Baseline 2 reference stack; they were not removed from the complete training dataset.
4. The DeBERTa expert is combined with the Baseline 2 stack. Three repeats of five pseudo-speaker grouped folds form the outer validation. Within each outer split, grouped inner validation selects a convex blend weight by duration-mix-weighted RMSE, then fits a linear affine calibrator. The full-data mean DeBERTa blend weight was 0.468 (median outer-fold weight 0.47; range 0.43–0.51); the full-data calibration slope was 1.07797 and intercept −0.27191.
5. Final scores are clipped to `[0,5]`. No test-label feedback or manual per-file edits were used.

The reason Baseline 3 worked was the **blend**: the DeBERTa text expert alone was not the strongest model, but its errors complemented the Baseline 2 audio/feature stack. On the frozen outer folds, the blend reduced error and improved correlation over the Baseline 2 reference.

## Validation and results

The following are separate evaluation types. Grouped out-of-fold (OOF) values estimate generalization on training clips; in-sample RMSE is a fit diagnostic and is not a validation score. The leaderboard values below were reported by the user from Kaggle and should not be compared numerically to OOF RMSE.

| Approach | Internal result | User-reported leaderboard score | Decision |
|---|---|---:|---|
| Baseline 0 — TF-IDF and engineered feature Ridge | Repeated OOF RMSE 0.8212, Pearson 0.7557 | 0.7332 | Replaced |
| Baseline 1 — Whisper 3 audio Ridge + CatBoost | Random-fold OOF RMSE 0.5813, Pearson 0.8863 | 0.4539 | Replaced; its CV protocol differs from later grouped validation |
| Baseline 2 — multimodal grouped stack | Baseline 3 outer-fold reference: RMSE 0.5676, Pearson 0.8286, duration-mix-weighted RMSE 0.5913 | 0.3891 | Improved by Baseline 3 |
| **Baseline 3 — Baseline 2 stack + fine-tuned DeBERTa** | **Nested grouped OOF RMSE 0.5265, Pearson 0.8546, weighted RMSE 0.5347**; better RMSE on 14/15 folds; paired mean fold gain 0.0398, bootstrap 95% interval `[0.0255, 0.0513]` | **0.3515** | **Selected** |
| Baseline 4 — revised groups and audio experts | Selected OOF stack did not beat Baseline 3 | 0.3602 | Rejected |
| Baseline 3.1 — ordinal/syntax auxiliary text expert | Fixed expert mix RMSE 0.6161, Pearson 0.7943; test-mix RMSE 0.5991, Pearson 0.7945 | Not promoted | Rejected |
| Baseline 3.2 — pairwise rank-loss DeBERTa expert | Best rank weight 0.02: clean clip-averaged OOF RMSE 0.6022, Pearson 0.8050; test-mix RMSE 0.5887, Pearson 0.8023 | Not promoted | Rejected; weaker than Baseline 3 |
| Transcript/acoustic Ridge experts and score recalibration | Best combined Ridge RMSE 0.7329, Pearson 0.6909; tested calibration variants also worsened the reference slightly | Not promoted | Rejected |

The Baseline 3.2 expert was compared on the same repeated v2 grouped OOF rows as the saved Baseline 3 reference: `0.5215 RMSE / 0.8579 Pearson` clean clip-averaged and `0.5344 / 0.8387` with test-duration-mix weights. Its standalone expert metrics were materially worse. A small test-mix blend showed only a marginal apparent change, with group-bootstrap intervals crossing zero, so it was not promoted. Baseline 3 remained the safer selection.

The Baseline 3 Phase 1 DeBERTa fit had **in-sample** RMSE `0.2566` on its 732 clean training clips and `0.4554` on all 769 training clips. These are in-sample figures, not OOF results and not evidence that those values will transfer to evaluation audio.

## How experiments were selected

- Keep a fixed grouped validation manifest when comparing candidate models so speakers or near-duplicate speech do not cross train/validation folds.
- Report both RMSE and Pearson correlation. Use duration-reweighted validation as a diagnostic for the train/evaluation duration-mix shift, alongside unweighted grouped OOF results.
- Treat score transformations, new expert families, and auxiliary losses as candidates only. Promote them only when grouped validation supports a stable improvement; leaderboard feedback alone is not used to tune the model.
- Preserve the training RMSE required by the challenge, clearly labeled as in-sample.
- Keep the score scale continuous; clip only to the valid score range and do not round.

These checks improved the project from user-reported score 0.7332 (Baseline 0) to 0.3515 (Baseline 3). This history does not guarantee a future leaderboard result or establish an exact target such as RMSE 0.50 / Pearson 0.90.

## Kept project files

- `baseline3_phase1_colab.ipynb` — Colab GPU notebook for the fine-tuned DeBERTa expert.
- `outputs/agreed_final/` — local Baseline 2 reference components used by the selected Baseline 3 blend.
- `outputs/baseline3_phase1/` — local fold predictions, metrics, reports, and diagnostics from DeBERTa training.
- `outputs/baseline3_phase2/` — local nested grouped validation, test components, report, and selected submission.
- `README.md` and `decisions.md` — final report and concise decision history.
- `submission.csv` — canonical final file for upload.

## Git handoff and large files

`.gitignore` ignores all workspace files by default. Git tracks only Markdown documentation, `baseline3_phase1_colab.ipynb`, the root `submission.csv`, and `.gitignore`. Competition audio, caches, model checkpoints, feature matrices, numeric output tables, and archived experiment files are excluded from Git to keep the handoff small and protect competition data. The retained non-Markdown reports and model outputs remain local and ignored.

The raw dataset and feature cache are private run inputs, not part of the Git handoff. To rerun the Colab notebook, place the original CSV/audio files and the required cache under the configured private Drive project root. The final submission and model-selection evidence are saved locally in the Baseline 3 output folders.

## Reproduction notes and limits

Run `baseline3_phase1_colab.ipynb` in a Colab GPU runtime with the project data and frozen Baseline 3 inputs available at the configured private Drive root. The saved Phase 1 outputs and Phase 2 reports are retained locally for audit. The final leaderboard result is the user-reported score 0.3515; local grouped OOF metrics are the model-selection evidence. Audio and derived feature data should remain private and be used only under the competition rules.
