# Referable Diabetic Retinopathy Detection (Messidor-2)

CM4126 Computer Vision coursework. A notebook that classifies retinal fundus images as referable (DR grade 2 or above) or not referable. It trains a baseline CNN, improves on it with transfer learning (VGG16 and ResNet50), tests histogram equalisation and data augmentation, explains predictions with Grad-CAM, and compares the results with Pham et al. (CVPR 2026).

## Colab
[https://colab.research.google.com/github/saumethan/CM4126-Referable-Diabetic-Retinopathy-Detection/blob/main/CM4126%20-%20Referable%20Diabetic%20Retinopathy%20Detection%20-%20Ethan%20Saum.ipynb](https://colab.research.google.com/github/saumethan/CM4126-Referable-Diabetic-Retinopathy-Detection/blob/main/CM4126%20-%20Referable%20Diabetic%20Retinopathy%20Detection%20-%20Ethan%20Saum.ipynb)

## Files

- `Computer_Vision_Coursework.ipynb`: the full notebook, with outputs saved.

## Data

The dataset is not included in this repository.

1. **Images:** download Messidor-2 from ADCIS (free registration): https://www.adcis.net/en/third-party/messidor2/
2. **Labels:** download `messidor_data.csv` from Kaggle: https://www.kaggle.com/datasets/google-brain/messidor2-dr-grades
3. Put `IMAGES.zip`, `messidor_data.csv` and `messidor-2.csv` (from the ADCIS download) in one folder.

## How to run

1. Open the notebook in Google Colab and select a GPU runtime (an L4 GPU was used).
2. Upload the data folder to your Google Drive.
3. In Section 2.2, set `DATA_DIR` to that folder.
4. Run all cells. Training all models takes a few hours.

A fixed seed (20) is used. Results may still vary slightly between runs because of GPU randomness.

## Results (test set, 264 images)

| Model | Test AUC | Sensitivity | Specificity | F1 |
|---|---|---|---|---|
| Baseline CNN | 0.707 | 0.886 | 0.273 | 0.454 |
| VGG16 | 0.864 | 0.743 | 0.876 | 0.712 |
| ResNet50 (chosen on validation) | 0.853 | 0.829 | 0.665 | 0.601 |
| ResNet50 + HE | 0.830 | 0.871 | 0.531 | 0.550 |
| EfficientNetV2 (Pham et al.) | 0.877 | | | |

The data is split by patient (70/15/15), so both eyes of a patient stay in the same set.
