# E-Commerce Sales Regression & Return Analysis

Exploratory data analysis and sales prediction on e-commerce transaction data (`clean_final_data.csv`) using Python (`pandas`, `numpy`, `scikit-learn`, `matplotlib`).

## Dataset Overview
- **Records & Columns:** 49,222 rows and 17 columns across 9,820 unique customers
- **Target & Key Predictors:** `Sales` modeled using `Quantity`, `Discount`, and `UnitPrice`
- **Order Outcomes:** ~8% combined return and cancellation rate (`Cancelled` and `Returned`)

## Model & Evaluation
- **Split:** 80/20 train-test split (9,845 test records)
- **Model:** Linear Regression (`scikit-learn`) trained on `Quantity`, `Discount`, and `UnitPrice`
- **Test Metrics:**
  - **MAE:** ~23.59
  - **$R^2$:** ~0.79

## Key Findings & Visualizations
- **Sales Prediction Fit:** Captures core order pricing and quantity patterns well overall, though linear predictions trail on higher-value orders and negative-sale adjustments.
- **Return & Cancellation Rates by Category:** Highest in **Stationery** (8.55%) and **Gaming** (8.24%), and lowest in **Wearables** (7.36%) and **Home Office** (7.59%).
- **Customer Segments:** Return and cancellation rates are fairly consistent across **Regular** (8.17%), **VIP** (7.91%), and **New** (7.80%) customers.

*(Add your saved chart files here once exported from your notebook, e.g.:)*
- `![Actual vs. Predicted Sales](images/actual_vs_predicted.png)`
- `![Return & Cancellation Rate by Category](images/category_return_cancel_rate.png)`

##Graphs
![Actual vs. Predicted Sales] (actual_vs_predicted_sales.png)
![top_factors_driving_revenue] (top_factors_driving_revenue.png)
![trending_vs_flop_products] (trending_vs_flop_products.png)
![average_smart_discount_by_customer_segment] (average_smart_discount_by_customer_segment.png)
![return_and_cancellation_rate_by_category] (return_and_cancellation_rate_by_category.png)
![product_category_quantity_by_customer_segment_and_age_group] (product_category_quantity_by_customer_segment_and_age_group.png)


## Project Structure
```text
├── analysis.ipynb          # Cleaning, EDA, linear regression, and visualizations
├── README.md               # Project summary and takeaways
├── .gitignore              # Ignored environment, cache, and local data files
└── images/                 # Exported charts for documentation
