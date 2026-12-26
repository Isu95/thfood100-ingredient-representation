# Are Ingredients Enough for Thai Food Classification? Code and data

Code, data and results for the paper *"Are Ingredients Enough for Thai Food Classification? Reference-Level
Ingredient Analysis and Comparison with Image-Level Representations"* (PeerJ Computer Science submission).

- Archive (code, data, saved SVM): Zenodo DOI `10.5281/zenodo.24831302` (reserved; active once the record is published)
- Dataset used: THFOOD-100 (Theera-Ampornpunt & Treepong, 2024), https://github.com/NawanolT/THFOOD-100.
  The images are **not** included here; follow the dataset authors' licence.

## Folder map

| Folder | Contents |
|---|---|
| `notebooks/` | Notebooks 01 to 14 (08 needs the prediction files made by 04 to 07) |
| `data/` | Cleaned ingredient lists, `class_labels.csv` (class id with English and Thai dish names; read by notebook 07), `class_id_to_name.csv`, `thfood100_split.csv` (the train/val/test split with restaurant IDs), and the saved YOLOE-PF feature files in `data/yoloe_features/` |
| `docs/` | `Appendix_S1_Exact_Bayes_accuracy.docx`: Appendix S1 as submitted (derivations, validation, sensitivity analyses) |
| `models/` | Saved SVM (downloaded from Zenodo, see `models/README.md`) |
| `results/` | Everything the notebooks write (see below) |

## Notebooks

| Notebook | Needs | What it produces (paper item) |
|---|---|---|
| `01_reference_list_analysis` | `data/Cleaned_Ingredients.xlsx` | Tables 1 and 2, Jaccard statistics |
| `02_partial_observation_simulation` | same | Monte Carlo validation of the exact reference-table accuracy for fixed q (Appendix S1, Table S1) |
| `03_yoloe_features_and_svm` | THFOOD-100 images, GPU | YOLOE feature cache, trained SVM (not needed to reproduce results) |
| `04_reproduce_yoloe_svm_results` | feature cache + saved SVM | YOLOE + SVM accuracy 39.08%, balanced accuracy 35.08%, macro-F1 33.02%; per-image predictions |
| `05_yolo26x_cls_train_eval` | THFOOD-100 images, GPU (ran on Kaggle, about 4.8 h) | YOLO26x-cls: 94.82% accuracy, 92.53% balanced accuracy, 92.82% macro-F1; per-image predictions |
| `06_swinv2t_train_eval` | THFOOD-100 images, GPU (ran on Kaggle) | SwinV2-T: 94.93% accuracy, 93.05% balanced accuracy, 93.20% macro-F1; per-image predictions |
| `07_mobileclip_svm` | THFOOD-100 images, GPU (ran on Kaggle) | MobileCLIP-B + SVM: 97.02% accuracy, 95.61% balanced accuracy, 96.04% macro-F1; per-image predictions |
| `08_statistics_mcnemar_bootstrap` | the prediction CSVs + split file | Tables 5 and 6: Wilson intervals, McNemar with Holm, restaurant bootstrap |
| `09_table4_yoloe_feature_categories` | YOLOE features + `results/yoloe/yoloe_261_features_categorized.csv` | Table 4: name-based classification of the 261 retained YOLOE categories |
| `10_heterogeneous_observation_sensitivity` | `data/Cleaned_Ingredients.xlsx` | Monte Carlo sensitivity analysis when the observation probability q varies between images (used to validate the exact results of notebook 11) |
| `11_exact_reference_table_accuracy` | `data/Cleaned_Ingredients.xlsx`, outputs of notebooks 02 and 10 | Exact reference-table Bayes accuracy (Equation 10, Table 3), exact accuracy for varying q (Equation 11), comparison with Monte Carlo (Appendix S1, Tables S1 and S2), YOLOE-matching q, and information retained by the reference table (Appendix S1, Table S5) |
| `12_yoloe_feature_subset_ablation` | `data/yoloe_features/*.npz`, `results/yoloe/yoloe_261_features_categorized.csv`, `results/predictions/yoloe_svm_test_predictions.csv` | Table 8: SVM refit on subsets of the 261 YOLOE features (no new YOLOE run). Run on Google Colab (several hours); the setup cell expects the five input files in one folder called `ablation_inputs` |
| `13_false_detection_sensitivity` | `data/Cleaned_Ingredients.xlsx` | Sensitivity to false detections (Appendix S1, Section S7, Tables S3 and S4) |
| `14_figure2_three_panels_colab` | `data/Cleaned_Ingredients.xlsx` (optional: `results/simulation/table3_partial_observation.csv`) | Figure 2 (three panels, exact curves). Written for Colab: put the input file(s) in a folder called `fig2_inputs` |

Run each notebook from the repository root or from `notebooks/`; paths are found automatically.
Notebooks 01, 02, 04, 10, 11, 13 and 14 run on a laptop CPU in a few minutes. Notebook 12 takes several hours.

## Results folder

| Folder | Files |
|---|---|
| `results/reference_lists/` | `table1_separability.csv`, `table2_collision_groups.csv`, `jaccard_pairs.csv`, `term_frequency_visible/nonvisible/combined.csv` |
| `results/simulation/` | `table3_exact.csv` (Table 3 in the paper, exact values); `exact_varying_q_visible.csv` (Figure 2b); `table3_partial_observation.csv` and `sensitivity_image_level_q.csv` (Monte Carlo estimates used for validation); `table_s_exact_vs_mc.csv`, `sensitivity_exact_beta.csv`, `yoloe_matching_q.csv`, `information_retained_bits.csv`, `false_detection_accuracy_grid.csv`, `false_detection_matching_q.csv` (Appendix S1 tables); `fig2_three_panels_exact.png/.pdf` (Figure 2 in the paper); `fig2_partial_observation.png/.pdf` (earlier single-panel version made by notebook 02) |
| `results/predictions/` | Per-image test predictions (13,376 rows each): `yoloe_svm_test_predictions.csv`, `yolo26x_test_predictions.csv`, `swinv2_test_predictions.csv`, `mobileclip_svm_test_predictions.csv`. Columns: `class_id, filename, true_label, pred_label` (`restaurant_id` optional) |
| `results/yoloe/` | `yoloe_svm_classwise_accuracy.csv`, `yoloe_261_features_categorized.csv` (the 261 retained categories with their name-based class), `table4_yoloe_feature_categories.csv`, `ablation/ablation_summary.csv` (Table 8) |
| `results/yolo26x/` | `yolo26x_cls_training_log.csv` (20 epochs), `yolo26x_cls_training_curves.png`, `yolo26x_cls_train_args.yaml` (full Ultralytics training settings), `yolo26x_cls_classwise_accuracy.csv` |
| `results/swinv2/` | `swinv2_stage1_history.csv`, `swinv2_stage2_history.csv` (training logs) |
| `results/mobileclip_svm/` | `mobileclip_svm_classwise_accuracy.csv`, `mobileclip_svm_confusion_matrix.png` |
| `results/statistics/` | `table5_overall_metrics.csv`, `table6_paired_comparisons.csv`, `bootstrap_replicates.csv` (output of notebook 08) |

Note: `filename` alone is not unique across classes; always join on `(class_id, filename)`.

## File names: Kaggle output to repository name

Notebooks 05 to 07 ran on Kaggle and wrote their files under the default names in the left column. For clarity the files
were renamed (model name first) when they were added to this repository; the notebooks themselves were left as run.

| Notebook | Name written by the notebook | Name in this repository |
|---|---|---|
| 05 YOLO26x-cls | `results.csv`, `results.png`, `args.yaml` | `results/yolo26x/yolo26x_cls_training_log.csv`, `..._training_curves.png`, `..._train_args.yaml` |
| 05 | `classwise_accuracy.csv` | `results/yolo26x/yolo26x_cls_classwise_accuracy.csv` |
| 05 | `all_test_predictions.csv` (converted by the last cell) | `results/predictions/yolo26x_test_predictions.csv` |
| 05 | `best.pt` | Zenodo: `yolo26x_cls_best.pt` |
| 06 SwinV2-T | `stage1_history.csv`, `stage2_history.csv` | `results/swinv2/swinv2_stage1_history.csv`, `swinv2_stage2_history.csv` |
| 06 | `test_predictions_with_confidence.csv` (converted by the last cell) | `results/predictions/swinv2_test_predictions.csv` |
| 06 | `swinv2_final.pth` | Zenodo: `swinv2t_final.pth` |
| 07 MobileCLIP-B + SVM | `classwise_accuracy_100_classes.csv`, `confusion_matrix_100_classes.png` | `results/mobileclip_svm/mobileclip_svm_classwise_accuracy.csv`, `mobileclip_svm_confusion_matrix.png` |
| 07 | `class_id_to_name.csv` | `data/class_id_to_name.csv` |
| 07 | `clip_svm_100classes.joblib` | Zenodo: `mobileclip_svm_model.joblib` |
| 07 | `train_clip_only.npz`, `val_clip_only.npz`, `test_clip_only.npz` (MobileCLIP-B features) | Zenodo: `mobileclip_features_train.npz`, `mobileclip_features_val.npz`, `mobileclip_features_test.npz` (image path column removed) |
| 03 YOLOE + SVM | `svm_model_full.joblib` | Zenodo: `yoloe_svm_model.joblib` |
| 03 YOLOE + SVM | `train_full_raw.npz`, `val_full_raw.npz`, `test_full_raw.npz` | `data/yoloe_features/yoloe_features_train.npz`, `yoloe_features_val.npz`, `yoloe_features_test.npz` |

The `models/` folder contains only a README because the weights are hosted on Zenodo.

## What the feature files are

Both feature sets are stored once so the SVMs can be refit or re-tested without a GPU or the images. Each `.npz` file holds
one array `X` (one row per image) plus `y` (dish name), `class_ids`, `filenames` and `restaurant_ids`.

| Files | Model | Content of each row of `X` | Where |
|---|---|---|---|
| `data/yoloe_features/yoloe_features_{train,val,test}.npz` | YOLOE prompt-free (`yoloe-26x-seg-pf`), 640 px, confidence 0.10 | 4,585 numbers, one per YOLOE vocabulary class: the highest detection confidence for that class in the image, or 0 if it was not detected (about 0.3% of entries are non-zero) | in this repository |
| `mobileclip_features_{train,val,test}.npz` | MobileCLIP-B | a 512-number image embedding, normalised to length 1 | Zenodo (too large for GitHub) |

Image counts: 29,387 train, 10,696 validation, 13,376 test. The YOLOE files also contain an `image_paths` column with the
paths used on the machine that extracted them; it can be ignored.

## Setup

```
pip install -r requirements.txt
```
