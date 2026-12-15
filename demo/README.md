# Glaze prediction demo (Streamlit)

Predicts color family, RGB color, surface finish and transparency of a glaze from its recipe chemistry,
firing cone range and firing atmosphere. Uses the four trained models of the project.

## Run
```
pip install -r requirements.txt
streamlit run app.py
```

## Files
- `app.py`: the web app.
- `models/`: the saved models and label encoders (`*.joblib`) created by the modeling notebooks.
  Put these files in a folder named `models` next to `app.py`.
- `sample_recipes.csv`: 25 glazes from the test set (48 feature columns) to try in the "Batch Prediction" page.

UMF values are computed from the oxide percentages with the standard Unity Molecular Formula
(checked against the UMF columns of the training data).
