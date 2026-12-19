# Instacart Market Basket Analysis

Product recommendations using association rules.

**Team:** Elza Asanova and Hovard Cholponbaev, group IEMIT-23
**Course:** Introduction to Data Mining and Storage

## Project Description
This project analyzes customer shopping baskets and provides product
recommendations using association rules (Apriori). The model is compared
with a simple baseline that always recommends the most popular products.

## Dataset
Source: https://www.kaggle.com/datasets/psparks/instacart-market-basket-analysis

Files used:
- `orders.csv` (3,421,083 rows)
- `products.csv` (49,688 rows)
- `order_products__train.csv` (1,384,617 rows)

## Repository Contents
| File | What it is |
|---|---|
| `Instacart.ipynb` | Main notebook: cleaning, database, SQL, charts, mining, metrics, dashboard |
| `instcartDB.zip` | Ready SQLite database (`instacart.db`) with the 3 cleaned tables |
| `схема.png` | Database schema picture |
| `shortReport.pdf` | Short project report |
| `AI log.pdf` | AI usage log |

## Technologies
Python, Pandas, NumPy, SQLite, Matplotlib, MLxtend, Ipywidgets

## Project Workflow
1. Data Collection
2. Data Cleaning (pandas)
3. SQLite Database (3 tables: orders, products, order_products)
4. Exploratory Data Analysis (SQL queries + charts)
5. Market Basket Analysis (Apriori + association rules)
6. Model Evaluation (Precision@5, Recall@5, Hit Rate@5 vs baseline)
7. Interactive Dashboard (ipywidgets)

## How to Run
1. Open `Instacart.ipynb` in Google Colab.
2. Download the three files listed above from Kaggle.
3. Upload them to Colab (Files panel → Upload, into `/content`).
   You can upload either the unzipped `.csv` files or the `.csv.zip`
   files that Kaggle gives; the notebook reads both.
4. **Wait until every upload is finished** (the progress circle at the
   bottom of the Files panel disappears). `orders.csv` is about 100 MB;
   if you run the notebook too early, pandas reads only part of the file.
   After loading, `orders.info()` must show 3,421,083 entries.
5. If `mlxtend` is missing, run `!pip install mlxtend`.
6. Click Runtime → Run all.
7. In the dashboard at the end, choose a product and a model
   (Association Rules or Baseline) to see the top-5 recommendations.

## Results
| Metric | Baseline | Association Rules |
|---|---|---|
| Precision@5 | 8.21% | 8.54% |
| Recall@5 | 4.33% | 4.54% |
| Hit Rate@5 | 32.29% | 33.10% |

## Conclusion
The Association Rules model showed a small improvement over the
popularity-based baseline on the test dataset. The recommendation system
helps identify products that customers may purchase together.

## Limitations
- Only a sample of 30,000 orders and the 150 most popular products were used.
- When a product has no rule, recommendations are filled with popular
  products, so both models often suggest the same items.
- The model does not use customer history, prices or stock availability.
