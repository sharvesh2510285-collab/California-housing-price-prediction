# California Housing Price Prediction

## Overview
A Machine Learning project that predicts median house values in California using the California Housing dataset.

The project explores different regression algorithms and compares their performance.

## Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Google Colab
- Joblib

## Machine Learning Models
1. Linear Regression
2. Decision Tree Regressor
3. Random Forest Regressor

## Model Performance

| Model | R² Score |
|---|---:|
| Linear Regression | 0.6254 |
| Decision Tree | 0.6352 |
| Random Forest | 0.8169 |

## Key Concepts Explored
- Data preprocessing
- Handling missing values
- One-hot encoding
- Train-test splitting
- Model evaluation
- Overfitting and underfitting
- Hyperparameter tuning using GridSearchCV
- Feature importance
- Feature engineering
- Model saving and loading using Joblib

## Best Model
Random Forest Regressor

**R² Score: 0.8169**

## Project Structure
```text
California-housing-price-prediction/
│
├── housing_price_prediction.ipynb
├── housing_preprocessor.pkl
├── requirements.txt
├── .gitignore
└── README.md
```

## Future Improvements
- Build an interactive web application.
- Experiment with additional regression algorithms.
- Improve model performance through feature engineering.
- Deploy the model.

## Model Storage

The trained Random Forest model is not included
because of its large file size (approximately 138 MB).

To reproduce the results:
1. Download the dataset.
2. Open the Jupyter Notebook.
3. Execute all cells to preprocess the data and train the model.

## Author
Sharvesh
