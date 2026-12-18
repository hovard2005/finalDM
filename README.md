# Instacart Market Basket Analysis

## Project Description
This project analyzes customer shopping baskets and
provides product recommendations using association rules.

## Dataset
Source:
https://www.kaggle.com/datasets/psparks/instacart-market-basket-analysis

## Technologies
- Python
- Pandas
- NumPy
- SQLite
- Matplotlib
- MLxtend
- Ipywidgets

## Project Workflow
1. Data Collection
2. Data Cleaning
3. SQLite Database
4. Exploratory Data Analysis
5. Market Basket Analysis
6. Model Evaluation
7. Interactive Dashboard

## How to Run
1. Open the project notebook in Google Colab.
2. Download the dataset from Kaggle.
3. Upload orders.csv, products.csv and
   order_products__train.csv.
4. Install mlxtend if required.
5. Run all notebook cells.
6. Select a product and a model in the dashboard.

## Results

| Metric | Baseline | Association Rules |
|---|---|---|
| Precision@5 | 8.21% | 8.54% |
| Recall@5 | 4.33% | 4.54% |
| Hit Rate@5 | 32.29% | 33.10% |

## Conclusion
The Association Rules model showed a small improvement
over the popularity-based baseline on the test dataset.
The recommendation system helps identify products
that customers may purchase together.
