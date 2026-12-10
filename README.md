# NYC Room Prediction

A machine-learning project for classifying Airbnb listing room types using New York City listing features. The repository includes an exploratory notebook, a trained model pipeline, and a FastAPI prediction endpoint.

## Prediction API
The `/predict` endpoint accepts listing features such as location, price, minimum nights, reviews, availability, and neighborhood, then returns a predicted room type and class probabilities.

## Run locally
Install FastAPI, Uvicorn, pandas, Pydantic, and joblib, then run from the repository root:

```bash
uvicorn main:app --reload
```

The API expects `Model_Pipeline.pkl` to be available at the path configured by `main.py`.
