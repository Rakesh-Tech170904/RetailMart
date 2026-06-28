# RetailMart Data Engineering Pipeline

A complete data engineering pipeline built as a technical assignment for **RetailMart Pvt. Ltd.** The pipeline ingests raw retail sales data from multiple CSV sources, cleans and transforms it, loads it into a SQLite database, and generates business insights.

---

## Problem Statement

RetailMart collects daily sales data from stores across India in three separate CSV files. The data is raw and messy — containing missing values, duplicates, and wrong data types. The goal is to build a pipeline that cleans, transforms, and loads this data for business reporting.

---

## Project Structure

```
RetailMart_Assignment/
│
├── RetailMart_Assignment.ipynb   # Main Jupyter Notebook (all tasks)
├── sales_data.csv                # Auto-generated: daily sales transactions
├── products.csv                  # Auto-generated: product catalog
├── stores.csv                    # Auto-generated: store information
├── retail_sales.db               # Auto-generated: SQLite database
└── README.md
```

---

## Tech Stack

| Tool / Library | Purpose | Reason |
|---|---|---|
| **Python 3.x** | Core language | Industry standard for data engineering |
| **Pandas** | Data ingestion, cleaning, transformation | Powerful DataFrame operations for ETL |
| **NumPy** | Statistical calculations on revenue | Efficient numerical computing |
| **SQLite3** | Database storage | Lightweight, zero-config SQL database |
| **Jupyter Notebook** | Development environment | Interactive, step-by-step execution |

---

## Data Sources

Three CSV files simulating real-world retail data:

- **sales_data.csv** — `sale_id, store_id, product_id, quantity, sale_date, amount`
  - Intentionally contains: missing values in `quantity` and `amount`, duplicate rows, and invalid data types
- **products.csv** — `product_id, product_name, category, price`
- **stores.csv** — `store_id, store_name, city, region`

---

## Tasks Completed

### Task 1 — Data Ingestion
- Loaded all three CSVs into Pandas DataFrames
- Printed shape and first 5 rows of each
- Identified and summarized missing values across all columns

### Task 2 — Data Cleaning
- Removed 1 duplicate row from `sales_data`
- Filled missing `quantity` values with `0`; dropped rows with null `amount`
- Converted `sale_date` to `datetime` format and `amount` to `float`

### Task 3 — Data Transformation
- Merged all three DataFrames using inner/left JOINs on `store_id` and `product_id`
- Created `total_revenue` column = `quantity × price`
- Used NumPy to compute mean, max, and min of `total_revenue`
- Grouped by `city` and sorted total revenue in descending order

### Task 4 — Data Loading (SQL)
- Loaded the final cleaned DataFrame into a SQLite database table `retail_sales`
- Queried Top 3 best-selling products by total quantity sold

### Task 5 — Reporting & Insights
- SQL query: total revenue per store per day
- Python summary report:
  - Total transactions: **12**
  - Total revenue: **₹1,64,000**
  - Top selling city: **Jaipur**
  - Top selling product: **Pen**

### Task 6 — Pipeline & Error Handling
- `run_pipeline()` function runs the full ETL (load → clean → transform → load to DB) in a single call
- `try-except` blocks handle `FileNotFoundError` and general exceptions gracefully

---

## Key Insights

- **Jaipur** generated the highest revenue (₹1,05,000) across all cities
- **Pen** was the top-selling product by quantity (20 units sold)
- **Bangalore** store had the highest single-day revenue (₹28,000 on 2026-06-02)
- Data quality issues found: 1 duplicate row, 2 missing `quantity` values, 1 missing `amount`

---

## How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/YOUR_USERNAME/RetailMart_Assignment.git
   cd RetailMart_Assignment
   ```

2. Install dependencies:
   ```bash
   pip install pandas numpy jupyter
   ```

3. Launch the notebook:
   ```bash
   jupyter notebook RetailMart_Assignment.ipynb
   ```

4. Run all cells from top to bottom. The CSV files and SQLite database will be auto-generated.

---

## Sample Output

**Top Cities by Revenue:**
| City | Total Revenue (₹) |
|---|---|
| Jaipur | 1,05,000 |
| Bangalore | 28,000 |
| Pune | 12,000 |

**Top 3 Products by Quantity Sold:**
| Product | Quantity |
|---|---|
| Pen | 20 |
| Notebook | 10 |
| Bottle | 5 |

---

## Author

Submitted as part of the **Data Engineer Technical Assignment** — Poornima TPO Placement Drive.
