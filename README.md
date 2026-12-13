# YOLOv8 & EfficientNet Explainability (Grad-CAM & Eigen-CAM)

Deep Learning project (`P_glebokie`) comparing Explainable AI (XAI) saliency methods (**Grad-CAM** and **Eigen-CAM**) on **YOLOv8** and **EfficientNet** models.

## Preview

![YOLOv8 Grad-CAM Results](new_version/YOLO-V8-CAM/results_gradcam.jpg)

| Object Detection | Segmentation | Classification |
| :---: | :---: | :---: |
| ![OD](new_version/YOLO-V8-CAM/images/od1.png) | ![Seg](new_version/YOLO-V8-CAM/images/seg1.png) | ![Cls](new_version/YOLO-V8-CAM/images/cls1.png) |

## Contents

- `EfficientNet.ipynb` — EfficientNet classification & saliency experiments
- `yolo_v8_gradcam (3).ipynb`, `eigencam-statistics.ipynb` — YOLOv8 Grad-CAM and Eigen-CAM statistical evaluations
- `new_version/` — Updated notebooks (`yolo_v8_eigencam.ipynb`, `yolo_v8_gradcam_test.ipynb`, `eigencam-statistics.ipynb`), `results.xlsx`, and `YOLO-V8-CAM/` (`yolo_cam` library and sample images)

> Note: Large COCO annotation files (`instances_train2017.json`), cached pickles (`images.pkl`), and `.pt` weights are excluded via `.gitignore`.
