# Connect Four Move Prediction ML

## Project Overview

This project focuses on predicting the next move in the Connect Four game using machine learning models.

The project was developed as part of a group machine learning project. This repository presents the models and work I contributed to the project.

## My Contribution

My contribution focused on developing and evaluating:

- Random Forest
- XGBoost + LightGBM weighted ensemble

## Dataset

The project uses Connect Four board-state data.

The input features represent the game board positions (`p1`–`p42`) along with the current player's turn. The target represents the predicted move.

## Models

### Random Forest

A Random Forest classifier was implemented and evaluated for Connect Four move prediction.

### XGBoost + LightGBM Ensemble

An ensemble approach combining XGBoost and LightGBM was implemented using weighted prediction probabilities.

The ensemble uses:

- XGBoost weight: `0.4`
- LightGBM weight: `0.6`

## Technologies

- Python
- Scikit-learn
- XGBoost
- LightGBM
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Project Structure

```text
Connect-Four-Move-PredictionML/
│
├── README.md
├── Connect_Four_ML_Models.ipynb
├── train.csv
├── val.csv
└── test.csv
```

### Files

- `Connect_Four_ML_Models.ipynb` — Notebook containing my contributed machine learning models and experiments.
- `train.csv` — Training dataset.
- `val.csv` — Validation dataset.
- `test.csv` — Test dataset.

## Note

This repository is a portfolio version of my contribution to a larger group machine learning project. It focuses specifically on the models I worked on.
