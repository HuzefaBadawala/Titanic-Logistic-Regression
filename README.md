# Titanic Logistic Regression

This project trains a Logistic Regression classifier using `processed_titanic.csv`.

## Steps
1. Load the processed dataset.
2. Separate `Survived` as target `y` and other columns as features `X`.
3. Keep numeric feature columns. Text columns such as Name, Ticket and Cabin are excluded because the model requires numeric input.
4. Split data into 80% training and 20% testing sets.
5. Train Logistic Regression with feature scaling.
6. Print test accuracy.
7. Save the fitted pipeline as `model.pkl` using joblib.

## Install
```bash
pip install -r requirements.txt
```

## Run
```bash
python train_model.py
```

The script creates `model.pkl` in the project folder. The saved pipeline includes the scaler and trained Logistic Regression model.
