# Predict the Success of Bank telemarketing - Kaggle Analysis

This repository contains my notebook for the **[Predict the Success of Bank telemarketing](https://www.kaggle.com/competitions/predict-the-success-of-bank-telemarketing/overview)** Kaggle competition.  
It covers exploratory data analysis, feature engineering, model building, and evaluation using various machine learning algorithms.

---

## Data
The dataset is **not included** in this repository due to size and Kaggle's terms of use.  
You can download it directly from the [competition page](https://www.kaggle.com/competitions/predict-the-success-of-bank-telemarketing/data).

After downloading, place the files in a folder named `data/` at the root of this repository before running the notebook locally.

---

## Run the Notebook

### Option 1: Open in Google Colab
Click the badge below to open and run the notebook in Colab:

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/thomas-samuel/bank_telemarketing_campaign/blob/main/marketing_campaign.ipynb)

---

### Option 2: Run Locally
Clone this repository and launch the notebook in Jupyter:

```bash
git clone https://github.com/thomas-samuel/bank_telemarketing_campaign.git
cd bank_telemarketing_campaign
pip install -r requirements.txt
jupyter notebook marketing_campaign.ipynb
```

---

## Requirements

Install dependencies using:
```
pip install -r requirements.txt
```

Dependencies include:
- numpy
- pandas
- matplotlib
- seaborn
- scikit-learn
- scipy
- xgboost
- imbalanced-learn
- lightgbm

---

## Repository Structure
```
.
├── marketing_campaign.ipynb      # Main notebook
├── requirements.txt    # Python dependencies
├── README.md           # Project documentation
└── .gitignore          # Ignored files (data, cache, etc.)

```

---
## Notes

- The notebook is written in Python 3.
- All results depend on the Kaggle dataset, which must be downloaded separately.
<<<<<<< HEAD
- Some steps (like hyperparameter searches) may take time to run.
=======
- Some steps (like hyperparameter searches) may take time to run.
>>>>>>> d32aaca (Cleaned notebook)
