# CAP6415-Age-Estimation.
CAP6415 Generative Prompt Age Estimation using ViT, CLIP, DINOv2, SigLIP 2, MiVOLO, SVR and PLS ensemble regression. Best validation RMSE: 4.591022.
# CAP6415 – Generative Prompt Age Estimation

## 1. Project Objective

The objective of this competition is to develop a machine learning model that predicts the age specified in the generative AI prompt used to create each image. Model performance is evaluated using Root Mean Squared Error (RMSE).

## 2. Dataset

- Training images: 424
- Testing images: 96
- Total images: 520
- Training age range: 4–103 years
- Image format: JPEG
- Evaluation metric: RMSE

## 3. Methodology

The solution combines multiple pretrained deep learning models to extract age-related image features.

### Pretrained Models

- Vision Transformer (ViT)
- CLIP
- DINOv2
- SigLIP 2
- MiVOLO v2

### Machine Learning Techniques

- Image preprocessing
- Feature extraction
- Image augmentation
- Face-focused feature extraction
- Ridge Regression
- Support Vector Regression (SVR)
- Kernel Ridge Regression
- Partial Least Squares (PLS)
- Hyperparameter optimization
- Ensemble regression

## 4. Experimental Results

| Model | Validation RMSE |
|---|---:|
| Ridge Regression | 6.724300 |
| Support Vector Regression | 6.029779 |
| CLIP Ensemble | 5.129200 |
| DINOv2 Ensemble | 5.026800 |
| SigLIP 2 Ensemble | 4.893000 |
| Image Augmentation | 4.817606 |
| MiVOLO Combined Model | 4.653927 |
| Fine-Tuned SVR | 4.629270 |
| Face Ensemble | 4.597735 |
| PLS + SVR | 4.596854 |
| Final Optimized Blend | 4.591022 |

## 5. Final Model

The final solution combines two prediction approaches:

- Face ensemble predictions: 50%
- PLS-based SVR predictions: 50%

### Final Performance

- Best validation RMSE: 4.591022
- Average RMSE across four validation splits: 4.639788
- Overall improvement over initial Ridge Regression: 31.73%
- Total test predictions: 96

These results represent local validation performance rather than the private leaderboard score.

## 6. Reproducibility Instructions

1. Download the original competition datasets from Kaggle and the provided FAU OneDrive link.
2. Open the Python notebook in Google Colab.
3. Install the required Python libraries.
4. Upload and extract the datasets.
5. Execute the preprocessing and feature extraction cells.
6. Train and evaluate the regression models.
7. Perform hyperparameter optimization.
8. Generate the final ensemble predictions.
9. Export the final submission CSV.

The solution was developed using a CPU runtime.

Random seeds used for validation: 42, 123, 2026 and 77.

## 7. Submission Format

The final submission contains two columns:

- Image: Image filename
- Age: Predicted age

The submission contains 96 predictions with no missing values.

**Final submission file:** Age_Final_Blend.csv

## 8. Solution Complexity

The project uses multiple pretrained deep learning architectures, image augmentation, facial feature extraction, supervised dimensionality reduction, regression optimization and ensemble learning.

Multiple validation splits were used to assess model stability and prediction accuracy.

## 9. Limitations

The relatively small training dataset and repeated hyperparameter optimization may lead to overfitting on validation splits. The actual private leaderboard RMSE may differ from the local validation results.

## 10. AI Assistance Disclosure

ChatGPT was used to identify and resolve coding errors and debug runtime issues. It also assisted with code development.

## 11. Conclusion

The combination of pretrained image features, face-focused analysis, regression techniques and ensemble learning significantly improved age estimation performance. The final model reduced the validation RMSE from 6.724300 to 4.591022, demonstrating an improvement of approximately 31.73%.
## 12. Kaggle Leaderboard Results

- Public Leaderboard Rank: 10
- Public Leaderboard RMSE: 4.93
- Best Local Validation RMSE: 4.591022
- Average Cross-Validation RMSE: 4.639788

### Leaderboard Evidence

![Kaggle Leaderboard](leaderboard_score.png)
