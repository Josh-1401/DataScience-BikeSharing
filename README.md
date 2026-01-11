# Bike Sharing Demand Prediction

A comprehensive analysis and prediction model for bike sharing rental patterns using machine learning techniques.

## Dataset

This project uses the Bike Sharing Dataset from UCI Machine Learning Repository.

**Source:** [UCI Bike Sharing Dataset](https://archive.ics.uci.edu/dataset/275/bike+sharing+dataset)

The dataset contains hourly bike rental data from 2011-2012, including weather information, seasonal data and user demographics.

## Project Overview

This analysis explores bike sharing patterns and builds predictive models to forecast hourly bike rental demand. The project includes:

- **Data Exploration**: Understanding rental patterns across different time periods, weather conditions and user types
- **Feature Engineering**: Cyclic encoding for time features and categorical variable transformation
- **Model Development**: Implementation of Linear Regression, Ridge Regression and Random Forest models
- **Model Evaluation**: Comprehensive comparison of model performance using RMSE and R² metrics

## Requirements

- Python 3.7+
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn

## Installation & Setup

1. Clone or download this repository
2. Ensure you have Python 3.7+ installed
3. Install required packages:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn
   ```

## Usage

1. Place the `hour.csv` dataset file in the project directory
2. Open `DataScience_project.ipynb` in Jupyter Notebook or JupyterLab
3. Run the cells sequentially to:
   - Load and explore the data
   - Perform data preprocessing
   - Train and evaluate machine learning models
   - Visualize results and model comparisons

## Key Findings

The analysis reveals important insights about bike rental patterns:

- **Peak Hours**: Highest rental activity during morning (8-9 AM) and evening (5-6 PM) rush hours
- **Weather Impact**: Clear weather significantly increases rental demand
- **Seasonal Trends**: Higher rentals during summer months
- **Working Day Patterns**: Different usage patterns between weekdays and weekends

## Project Structure

```
├── DataScience_project.ipynb    # Main analysis notebook
├── hour.csv           # Bike sharing dataset
└── README.md          # Project documentation
```

## License

This project is for educational purposes. The dataset is publicly available from UCI Machine Learning Repository.