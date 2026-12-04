## Restaurant Sales Analysis

Sales analysis of an restaurant with Python, SQL and pandas. The data covers September 2015 to August 2019: 74,818 order lines and 445,058 in total revenue.

[Open the notebook in Colab](https://colab.research.google.com/drive/1V_dldTw_4tPBBEPEBVUZIzVGE0hJfGSw?usp=sharing)

## Tools

Python, SQLite, pandas, matplotlib, Google Colab.

## Data

The source is a SQLite database with 3 tables:

| Table | Content |
|---|---|
| `restaurant_order` | order id and date and time |
| `restaurant_orderitem` | products and quantity in each order |
| `restaurant_product` | product name and price |

I joined the 3 tables with SQL into one table and saved it as a CSV file.

## Visualization

### 1. Top-10 products by quantity

The top-10 products give 42.8% of all units sold. Most of them are cheap sides: Plain Papadum (10,648 units), rice, naan and sauces.

### 2. Top-10 products by revenue

The top-10 products give only 28.5% of revenue, so revenue is spread over many products. Chicken Tikka Masala is #1 by revenue (22,133) but only #8 by quantity. Plain Papadum is #1 by quantity but is not in the top-10 by revenue.

### 3. Revenue by hour

The restaurant earns mostly in the evening. The hours from 17:00 to 20:00 give 70% of revenue, with the peak at 18:00. A small lunch peak is at 12:00-13:00.

### 4. Revenue by day of the week

Friday and Saturday give 48% of the weekly revenue. Each of them earns about 2.4 times more than an average day from Monday to Thursday.
