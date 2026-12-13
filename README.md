# Superstore Sales Analysis – Synent Internship Task 5

**Author:** Chandika Ganewatte

## Problem Statement
Analyze the business performance of a retail superstore: how revenue trends month to month, which products sell best, and where profit is made or lost.

## Dataset
- **Source:** Sample – Superstore (Kaggle / Tableau sample data), `data/Sample-Superstore.csv`
- 9,994 order lines, 21 columns, Jan 2015 – Dec 2018
- Key fields: Order Date, Ship Mode, Segment, Region, State, Category, Sub-Category, Product Name, Sales, Quantity, Discount, Profit
- `data/superstore_cleaned.csv` is the cleaned output of the notebook

## Approach
1. **Cleaning:** removed 806 non-order rows (extra sheets appended to the export), checked duplicates (none), converted dates and types, fixed 11 missing postal codes (all Burlington, VT), engineered year/month fields.
2. **Monthly revenue trends:** monthly line with 3-month average, yearly growth, month × year heatmap, seasonality share.
3. **Top-selling products:** top 10 by revenue and by units, with profit overlay; sub-category comparison.
4. **Profit analysis:** category, sub-category, region, segment, state, and the effect of discounts.

## Key Results
- **$2.30M sales, $286K profit (12.5% margin)** from 5,009 orders and 793 customers.
- Sales grew +29.5% in 2017 and +20.4% in 2018 after a flat 2016.
- **Nov + Dec = 29.5% of sales**; Jan–Feb are the weakest months.
- Top product: Canon imageCLASS 2200 copier ($61.6K sales, $25.2K profit); 3 of the top-10 sellers lose money.
- Technology and Office Supplies earn ~17% margins; **Furniture earns only 2.5%**. Tables, Bookcases and Supplies lose money.
- **Discounts are the main leak:** 0% discount = 29.5% margin; above 20% every band loses money. Loss-making lines cost $156K (54.5% of net profit).
- Central region has the lowest margin (7.9%) and highest discounts (24%); Texas, Ohio, Pennsylvania and Illinois are the worst states.

## Recommendations
Cap discounts near 20%, reprice or drop loss-making Furniture lines and the Cubify 3D printers, audit the Central region, plan inventory and promotions around the Q4/September peaks, and push high-margin lines (Copiers, Accessories, Paper).

## How to Run
```bash
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook Superstore_Sales_Analysis_Synent_Internship.ipynb
```

## Limitations
Profit is taken as recorded (no cost breakdown); the data is a sample covering 2015–2018 only; findings show association, not causation.

##Deploy_Link
https://synent-task5-superstoresalesanalysis-chandika-8rhjhg4mgucxo4ee.streamlit.app/
