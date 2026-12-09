# Disease Prediction Using Patient Health Records

**Group 1 | ITAI 1371 – Intro to Machine Learning**  
**Professor:** Viswanatha Rao  
**Team Members:** Tien Manh Nguyen, Viktoriya Kurmisheva, and Zaid Alayedy

## Project Overview

This project explores how machine learning can predict disease outcomes using patient health records. We developed the original version during the midterm and improved it for the final project based on the professor's feedback. We refined our preprocessing methods, retrained six classifiers, and compared two ensemble approaches. We also investigated possible reasons for weak predictive performance.

## Dataset and Preprocessing

The original dataset contains 10,000 patient records. We excluded 5,026 records with missing or invalid target labels and used the remaining 4,974 for binary classification. Our target variable is `Has_Disease`.

| Dataset | Split | Records |
|---|---:|---:|
| Training | 70% | 3,481 |
| Validation | 15% | 746 |
| Testing | 15% | 747 |

We performed exploratory data analysis, statistical association tests, missing-value imputation, categorical encoding, feature engineering, scaling, and class balancing. We fitted preprocessing parameters using training data only.

## Models and Experiments

- Logistic Regression
- Decision Tree
- Random Forest
- Gradient Boosting
- K-Nearest Neighbors (KNN)
- Support Vector Classifier (SVC)
- Dummy Classifier (baseline)
- Soft Voting Ensemble
- Bayesian Model Averaging

We conducted 70 candidate experiments across two main retraining cycles and explored 78 additional configurations involving advanced boosting, feature engineering, cleaning, and imputation. Five of the six main classifiers improved their validation ROC-AUC during retraining.

## Final Results

We evaluated accuracy, precision, recall, F1-score, and ROC-AUC. We used validation ROC-AUC as our primary model comparison metric.

| Model | Validation ROC-AUC | Test ROC-AUC |
|---|---:|---:|
| Logistic Regression | 0.5278 | 0.4941 |
| Decision Tree | 0.5106 | 0.5001 |
| Random Forest | 0.5424 | **0.5171** |
| Gradient Boosting | 0.4868 | 0.5042 |
| KNN | 0.5477 | 0.4958 |
| SVC | 0.5540 | 0.5059 |
| Soft Voting | 0.5676 | 0.5074 |
| Bayesian Model Averaging | **0.5715** | 0.5016 |

Soft Voting achieved the highest validation accuracy of 56.43%. Gradient Boosting achieved the highest test accuracy of 50.74%.

## Key Findings and Limitations

Despite extensive experimentation, the models showed weak predictive performance. More than half of the original records had missing or invalid target labels, and the strongest absolute Pearson correlation with the target reached only 0.0277. These findings suggest potential dataset limitations but do not establish a definitive cause. Validation improvements did not reliably carry over to testing. Since we previously evaluated the same test partition, future work should use a fresh independent test set. The current models are not suitable for reliable medical predictions.

## Repository Contents

| File | Description |
|---|---|
| `Group1_Final_ML_Project.ipynb` | Combined midterm and final project notebook |
| `Patient_Health_Records_Raw.csv` | Original dataset |
| `Patient_Health_Records_Clean_Training.csv` | Exported preprocessed and balanced training data |
| `Group1_ModelDiscussionGuideline.xlsx` | Validation and testing comparison table |
| `Final_Report_Group1_ITAI1371.pdf` | Project methodology, results, and analysis |
| `Group1_Final_ML_Presentation_ITAI1371.pdf` | Four-slide project presentation |
| `FinalJournal_C_Group1_ITAI1371.pdf` | Individual team member contributions |
| `FinalJournal_R_Group1_ITAI1371.pdf` | Individual team member reflections |

## How to Run

1. Open `Group1_Final_ML_Project.ipynb` in Jupyter Notebook or Google Colab.
2. Place `Patient_Health_Records_Raw.csv` beside the notebook or upload it when prompted in Colab.
3. Install the required libraries if needed:

   ```bash
   pip install pandas numpy matplotlib scipy scikit-learn imbalanced-learn catboost xgboost lightgbm
   ```

4. Run the notebook from top to bottom to reproduce the workflow, generate evaluation tables and graphs, and export the experiment results.

## Tools and Technologies

Python, Jupyter Notebook, Google Colab, Pandas, NumPy, Matplotlib, SciPy, Scikit-learn, Imbalanced-learn, CatBoost, XGBoost, and LightGBM.
