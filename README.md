# LeafAI — Plant Disease Classification

LeafAI is a deep learning project that classifies plant diseases from leaf images across 38 classes.

## Models

Three approaches are compared:

1. Custom CNN trained from scratch.
2. ResNet18 with transfer learning as a feature extractor.
3. ResNet18 fine-tuned for plant disease classification.

## Model Performance

| Model | Validation Accuracy | Macro F1-Score |
|---|---:|---:|
| Custom CNN | 91.71% | 91.71% |
| ResNet18 Feature Extraction | 94.58% | 94.58% |
| ResNet18 Fine-Tuning | 98.80% | 98.78% |

**Note:** Results are from a validation set of 17,572 images, not an independent test set.

## Project Analysis

- Dataset auditing and leakage checks.
- Model comparison and error analysis.
- Confusion matrices and class-wise performance reports.
- Grad-CAM visualisations.
- Masking-based experiments to examine model attention.

## Project Structure

    LeafAI/
    ├── LeafAI_Portfolio.ipynb
    ├── supplementary/
    │   ├── 01_data_audit_and_leakage_check_final.ipynb
    │   ├── 02_results_and_error_analysis_final.ipynb
    │   └── 03_gradcam_explainability_final.ipynb
    ├── Models/
    │   ├── Data_Audit_Results/
    │   ├── Evaluation_Results/
    │   ├── corrected/
    │   └── results/
    ├── .gitignore
    └── README.md

## Dataset

New Plant Diseases Dataset from Kaggle:

`vipoooool/new-plant-diseases-dataset`

The dataset and trained model checkpoints are not included in this repository.

## Technologies

- Python
- PyTorch
- Torchvision
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Grad-CAM
- Gradio
