# Adult Income Predictor — Flask + Material UI

A clean Material Design web app that serves your trained Random Forest model.

---

## Project Structure

```
adult_income_app/
├── app.py                  ← Flask backend
├── templates/
│   └── index.html          ← Material UI frontend
├── model.pkl               ← your trained model  (copy here)
└── columns.pkl             ← your model columns  (copy here)
```

---

## Setup

### 1. Copy your model files
Put `model.pkl` and `columns.pkl` (produced by the notebook) into the same folder as `app.py`.

### 2. Install dependencies
```bash
pip install flask scikit-learn pandas numpy
```

### 3. Run
```bash
python app.py
```

Then open **http://localhost:5000** in your browser.

---

## How it works

- The form collects all the features the model was trained on (age, workclass, education, occupation, marital status, relationship, race, gender, country, capital gain/loss, hours-per-week).
- On submit, the frontend POSTs JSON to `/predict`.
- Flask reconstructs the one-hot-encoded feature vector to match `columns.pkl`, runs `model.predict` and `model.predict_proba`, and returns the label + confidence.
- The result card shows the prediction, confidence %, and a dual probability bar.

---

## Feature encoding (matches the notebook exactly)

| Feature | Encoding |
|---|---|
| gender | `gender_Male`, `gender_Female` |
| occupation | `occupation_*` (14 categories) |
| marital-status | `marital_status_*` (7 categories) |
| relationship | `relp-status_*` (6 categories) |
| race | `race_*` (5 categories) |
| native-country | `country_*` (41 categories) |
| workclass | `workclass_*` (8 categories) |
| educational-num | numeric (1–16) |
| age, hours-per-week, capital-gain, capital-loss | numeric |
