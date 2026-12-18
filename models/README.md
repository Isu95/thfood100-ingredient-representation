# models/

`yoloe_svm_model.joblib` (137 MB; called `svm_model_full.joblib` in the training run) is too large for GitHub and is hosted on Zenodo:

- DOI: `10.5281/zenodo.24831302` (reserved; active once the record is published)
- Direct link: https://zenodo.org/records/24831302/files/yoloe_svm_model.joblib?download=1

Notebook 04 downloads it automatically into this folder if it is missing
(set `MODEL_URL` in its first code cell). It was saved with scikit-learn 1.6.1.

Also hosted on Zenodo (not in this repository):
- `yolo26x_cls_best.pt` (57.3 MB), the fine-tuned YOLO26x-cls weights from notebook 05 (the file is called `best.pt` in the training run; it is the epoch-19 checkpoint chosen by validation fitness).
- `swinv2t_final.pth` (111 MB), the fine-tuned SwinV2-T weights from notebook 06 (the file is called `swinv2_final.pth` in the training run).
- `mobileclip_svm_model.joblib` (110 MB), the fitted StandardScaler + SVM from notebook 07 (called `clip_svm_100classes.joblib` in the training run).
- `mobileclip_features_train.npz`, `mobileclip_features_val.npz`, `mobileclip_features_test.npz` (about 56, 20 and 26 MB), the 512-dimensional MobileCLIP-B embeddings used to fit and test the SVM (arrays `X`, `y`, `class_ids`, `filenames`, `restaurant_ids`). Load with `np.load(path)`; no GPU or images are needed to refit the SVM from these.
