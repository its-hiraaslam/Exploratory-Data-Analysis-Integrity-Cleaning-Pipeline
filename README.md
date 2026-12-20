<p align="center"><img src="assets/banner.svg" alt="Exploratory Data Analysis & Integrity Cleaning Pipeline" width="100%"></p>

## The Project in 3 Steps

<p align="center"><img src="assets/pillars.svg" alt="Business problem, analytical approach, key results" width="100%"></p>

## Data Quality Report

<p align="center"><img src="assets/data_quality.svg" alt="Data quality report" width="100%"></p>

## Data Visualizations & Model Outputs

### How the data is distributed

<p align="center"><img src="assets/distributions_histograms.svg" alt="Histograms of numeric columns" width="100%"></p>

<p align="center"><img src="assets/distributions_boxplots.svg" alt="Boxplots of numeric columns" width="100%"></p>

### Where the revenue comes from

<p align="center"><img src="assets/revenue_insights.svg" alt="Revenue by category, region, month and payment method" width="100%"></p>

### Interactive dashboard

<p align="center"><img src="assets/dashboard.svg" alt="Interactive sales dashboard" width="100%"></p>

## Workflow & Analytics Pipeline

<p align="center"><img src="assets/cleaning_workflow.svg" alt="Data cleaning and integrity workflow" width="100%"></p>

<p align="center"><img src="assets/analytics_pipeline.svg" alt="5-stage analytics pipeline" width="100%"></p>

## Key Numbers

| Measure | Result |
|---------|--------|
| Orders analysed | 5,000 (12 columns) |
| Missing values / duplicates | 0 / 0 |
| Revenue outliers (IQR rule) | 67 orders above $3,257.43 (4,933 rows after filtering) |
| Total revenue | $5.11M, average order $1,022 |
| Revenue by category | Electronics $1.83M · Clothing $1.53M · Home $0.98M · Beauty $0.77M |
| Revenue by region | West $1.35M · North $1.28M · South $1.25M · East $1.24M |
| Revenue by payment method | Card $2.37M · COD $1.79M · Wallet $0.96M |
| Strongest / weakest month | May ≈ $0.48M / April ≈ $0.40M |

## Recommendations for Stakeholders

- **Categories:** Electronics brings about 36% of revenue, so keep its stock and promotions a priority; review pricing and offers for Beauty ($0.77M).
- **Regions:** the gap between the best (West) and weakest (East) region is only about 9%, so growth is more likely to come from categories than from regions.
- **Payments:** Card is the top payment method (about 46% of revenue) and COD is still large (about 35%), so keep card checkout reliable and plan for COD handling.
- **Seasonality:** May is about 20% above April; find out what drove May and plan campaigns for the weaker months.

*These are suggestions based on the results above and should be validated with the business.*

## About the Data & Limitations

- Dataset: `ecommerce_sales_analytics_5000.csv` with `order_id`, `order_date`, `customer_id`, `product_category`, `region`, `quantity`, `unit_price`, `discount`, `payment_method`, `delivery_days`, `customer_rating` and `revenue`.
- Revenue matches `quantity × unit_price × (1 − discount)` on the first 5 rows (a manual check, not part of the notebook).
- The 67 outliers are valid high-value orders, so totals and charts use all 5,000 orders; `df_filtered` (4,933 rows) shows the outlier treatment.
- No missing values were found, so the median/mode rule did not change any data.

## Run It Yourself

```bash
git clone https://github.com/its-hiraaslam/Exploratory-Data-Analysis-Integrity-Cleaning-Pipeline.git
cd Exploratory-Data-Analysis-Integrity-Cleaning-Pipeline
pip install -r requirements.txt
jupyter notebook task2-eda.ipynb
```

The notebook reads `../ecommerce_sales_analytics_5000.csv`, so place the CSV one folder above the project folder (or change the path in the first code cell), then use *Kernel → Restart & Run All*. On Windows use `py -m pip ...`; on Linux/macOS `python3 -m pip ...`. Open `interactive_sales_dashboard.html` in any browser for the interactive dashboard.

```text
Exploratory-Data-Analysis-Integrity-Cleaning-Pipeline/
├── README.md
├── requirements.txt
├── task2-eda.ipynb                      # all code, outputs and findings
├── interactive_sales_dashboard.html     # interactive Plotly dashboard
└── assets/                              # README graphics and notebook chart images
```

---

**Author:** Hira Aslam · [github.com/its-hiraaslam](https://github.com/its-hiraaslam)
