# Sales Dashboard

An interactive Power BI dashboard analyzing 500 orders from 2018 across 19 Indian states: sales, profit, order volume and payment methods.

![Sales Dashboard](Images/Sales_Dashboard.png)

## Key numbers

| Metric | Value |
|---|---|
| Total sales | 437,771 |
| Total profit | 36,963 |
| Profit margin | 8.44% |
| Total orders | 500 |
| Quantity sold | 5,615 |

## Insights

- **Printers earn the most profit** (8,606), followed by Bookcases (6,516) and Saree (4,057).
- **Five sub-categories lose money:** Furnishings, Electronic Games, Kurti, Skirt and Leggings. Electronic Games does so despite 39,168 in sales.
- **Four months end in a loss:** May, July, September and December. May is the worst (-3,730).
- **November is the most profitable month** (10,253), while January has the highest sales (61,632).
- **Cash on delivery leads** with 43.74% of quantity sold.

### By category

| Category | Sales | Profit | Quantity |
|---|---|---|---|
| Electronics | 166,267 | 13,162 | 1,154 |
| Clothing | 144,323 | 13,325 | 3,516 |
| Furniture | 127,181 | 10,476 | 945 |

## What's in the dashboard

- Summary cards for profit, sales, profit margin and orders
- Profit by sub-category
- Sales, profit and orders by month
- Quantity by payment mode
- Sales against profit by sub-category
- State and category filters

## Project structure

```
.
├── Sale_Report.pbix
├── Dataset/
│   ├── Orders.csv
│   └── Details.csv
├── Images/
│   └── Sales_Dashboard.png
└── README.md
```

## Data

The two tables join on `Order ID`.

| File | Rows | Columns |
|---|---|---|
| `Orders.csv` | 500 | Order ID, Order Date, CustomerName, State, City |
| `Details.csv` | 1,500 | Order ID, Amount, Profit, Quantity, Category, Sub-Category, PaymentMode |

## How to open it

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (Windows).
2. Download or clone this repository.
3. Open `Sale_Report.pbix`.

To refresh the data, point the sources to your local copies of the CSV files in **Transform data > Data source settings**.
