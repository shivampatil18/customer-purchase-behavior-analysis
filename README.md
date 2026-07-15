# Customer Purchase Behavior Analysis — Festive Season Sales

Exploratory and segment-level analysis of ~11,000 festive-season retail transactions to understand who buys, what they buy, and which customer segments actually drive the most value per order — not just the most total revenue.

## Objective

Retailers often look at *total* sales by segment and stop there. But total revenue can be misleading — a segment might look "best" simply because it has more customers or more orders, not because each purchase is more valuable. This project goes past basic descriptive stats to answer:

- Which customer segments (age, gender, occupation, marital status, region) actually spend the most, and does that hold up when measured by **average order value** instead of totals?
- Which product categories are high-volume vs. high-value, and does that distinction matter for strategy?
- Is regional revenue evenly spread, or concentrated in a few zones?
- What's the single most valuable micro-segment (age × occupation) for targeted campaigns?

## Tech Stack

- **Python** — Pandas, NumPy for data cleaning and aggregation
- **Matplotlib / Seaborn** — visualization
- **Jupyter Notebook** — exploratory workflow

## Project Structure

```
customer-purchase-behavior-analysis/
│
├── data/
│   └── Diwali_Sales_Data.csv          # raw transaction-level sales data
├── notebooks/
│   └── Diwali_Sales_Analysis.ipynb    # full EDA + extended segment analysis
├── images/                             # (optional) exported chart snapshots
└── README.md
```

## Analysis Approach

**Part 1 — Baseline EDA**
Cleaning, missing value handling, and standard breakdowns by gender, age group, state, marital status, occupation, and product category — establishing who the customers are and what they buy.

**Part 2 — Extended Segment Analysis (beyond basic totals)**
- **Average Order Value (AOV) by category** — separates high-volume categories (Food, Clothing) from high-value-per-order categories (Auto, Furniture, Tupperware).
- **Zone-level concentration** — checks whether revenue is evenly distributed across regions or concentrated.
- **Re-testing the "married customers spend more" assumption** — total revenue vs. AOV tell different stories; this section checks which one actually holds.
- **Age × Occupation micro-segmentation** — identifies the single highest-value combination rather than looking at each dimension separately.

## Key Findings

- **Total revenue and average order value tell different stories.** Categories like Food and Clothing dominate by volume, but Auto, Furniture, and Tupperware generate the highest revenue *per order* — relevant if the business goal is order count vs. revenue efficiency.
- **Revenue is heavily concentrated by region.** The Central zone alone accounts for a disproportionate share of total sales compared to the other four zones combined.
- **The "married customers have higher purchasing power" narrative needed a second look.** Married customers do generate more *total* revenue, but that's because there are more of them in the dataset — their **average order value is actually not higher** than unmarried customers'. This is the kind of distinction that changes how you'd interpret "purchasing power."
- **The single highest-value micro-segment is 26–35 year-olds working in IT**, ahead of the same age group in Healthcare and Aviation — a more precise targeting insight than age or occupation alone.

## How to Run

```bash
git clone https://github.com/shivampatil18/customer-purchase-behavior-analysis.git
cd customer-purchase-behavior-analysis
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook notebooks/Diwali_Sales_Analysis.ipynb
```

## Author

**Shivam Patil**
[LinkedIn](https://linkedin.com/in/shivampatil18) · [GitHub](https://github.com/shivampatil18)
