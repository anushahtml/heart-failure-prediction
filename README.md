# Heart Failure Prediction

Predicts heart failure risk from clinical patient features using a Random Forest classifier.  
**Accuracy: 87.5%** on held-out test set (184 patients).

---

## Dataset

**Source:** [Kaggle — Heart Failure Prediction](https://www.kaggle.com/datasets/fedesoriano/heart-failure-prediction)  
918 patients · 11 clinical features · Binary target: `HeartDisease` (0 = No, 1 = Yes)

| Feature | Description |
|---------|-------------|
| Age | Patient age in years |
| Sex | M/F |
| ChestPainType | TA, ATA, NAP, ASY |
| RestingBP | Resting blood pressure (mmHg) |
| Cholesterol | Serum cholesterol (mg/dL) |
| FastingBS | Fasting blood sugar > 120 mg/dL (1/0) |
| RestingECG | ECG results |
| MaxHR | Maximum heart rate achieved |
| ExerciseAngina | Exercise-induced angina (Y/N) |
| Oldpeak | ST depression |
| ST_Slope | Slope of peak exercise ST segment |

> Download `heart.csv` from Kaggle and place in `data/heart.csv` before running.

---

## Project Structure

```
heart-failure-prediction/
├── data/                            # Add heart.csv here (from Kaggle)
├── notebooks/
│   └── heart_failure_prediction.ipynb
├── requirements.txt
└── README.md
```

---

## Results

| Metric | Score |
|--------|-------|
| Accuracy | **87.5%** |
| Precision (Heart Disease) | 0.90 |
| Recall (Heart Disease) | 0.89 |
| F1 (Heart Disease) | 0.89 |

---

## Key Findings

- `ST_Slope`, `ExerciseAngina`, and `Oldpeak` were the strongest predictors of heart disease
- Model generalizes well with no signs of overfitting (918-row dataset, clean features)
- Class balance is reasonable: 55% heart disease, 45% no disease

---

## Installation

```bash
git clone https://github.com/anushahtml/heart-failure-prediction.git
cd heart-failure-prediction
pip install -r requirements.txt
jupyter notebook
```

---

## Tech Stack

`Python` · `pandas` · `scikit-learn` · `seaborn` · `matplotlib` · `Jupyter`

---

**Anu Bogati** · [linkedin.com/in/anushabogati71](https://linkedin.com/in/anushabogati71)
