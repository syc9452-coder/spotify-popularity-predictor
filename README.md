# Spotify Success Predictor

An interactive machine learning application exploring the relationship between musical characteristics and track popularity using a dataset of 114,000 Spotify tracks across 114 genres.

## Features

- Exploratory data analysis and genre-specific visualizations.
- Interactive popularity prediction using multiple linear regression.
- Analysis of 12 predictor variables, including tempo, energy, danceability and acousticness.
- Model evaluation using an 80/20 train-test split and Mean Absolute Error (MAE).
- Interactive visualization of regression coefficients.

## Technologies

Python, Streamlit, pandas, NumPy, scikit-learn, Matplotlib and Seaborn.

## Installation

Install the required dependencies:

`pip install -r requirements.txt`

Launch the application:

`streamlit run streamlit_app.py`

## Limitations

The model estimates popularity based on available track characteristics. It does not account for external factors such as marketing, artist recognition or release timing. Observed relationships do not necessarily imply causation.

## Academic Context

Developed as part of a Data Science course at New York University.
