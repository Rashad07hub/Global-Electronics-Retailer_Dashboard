# Global Electronics Retailer Dashboard (Power BI)

A 5-page Power BI report for a global electronics retailer, covering sales,
profit, customers, orders and products with year-over-year comparisons and a
dynamic Top N product view.

**Report pages:** Executive Overview · Sales Analysis · Product Analysis ·
Customer Analysis · Geographic Analysis

> **Screenshot coming soon.** Add `images/dashboard-overview.png` and the `.pbix`
> file to show the finished report here.

## Business questions

- Are sales, profit, orders and customers growing year over year?
- Which products, brands and countries contribute the most profit?
- What is the average order value and the average selling price?
- Which are the top N products by sales, for any N the user picks?

## DAX measures

The report uses 40+ DAX measures, all in [`dax/measures.dax`](dax/measures.dax):

| Area | Measures |
| --- | --- |
| Customers | Total customers, previous year, YoY %, sales per customer, customer rank |
| Orders | Total orders, previous year, YoY %, average order value, total quantity |
| Products | Products sold, previous year, average revenue per product |
| Sales | Total sales, previous year, YoY %, YTD sales, YTD growth %, average selling price |
| Cost and profit | Total cost, total profit, profit margin, YoY %, YTD profit, profit contribution by brand and by country |
| Top N | Product rank, Top N selection (what-if parameter), dynamic Top N title |
| KPI cards | ▲ / ▼ arrows, green/red colour and "x.x% YoY" labels for sales, orders, profit, margin and customers |

`SalesAmount` and `CostAmount` are calculated columns on the `Sales` table; the
rest are measures.

### Example: dynamic Top N products

```DAX
Product Rank =
RANKX(
    ALLSELECTED(Products[Product Name]),
    [TotalSales],
    ,
    DESC,
    DENSE
)

Show Top N Product =
VAR N = 'Sales'[Selected Top N]
VAR ProductRank = [Product Rank]
RETURN
IF(ProductRank <= N, 1, 0)
```

### Example: YoY label for a KPI card

```DAX
YoY Display =
VAR Growth = [Sales YoY %]
VAR Arrow =
    SWITCH(
        TRUE(),
        Growth > 0, "▲ ",
        Growth < 0, "▼ ",
        "— "
    )
RETURN
    Arrow & " " & FORMAT(Growth, "0.0%") & " YoY"
```

## Data model

Star schema with a `Sales` fact table and `Products`, `Customers` and `Date`
dimension tables. Time intelligence uses `SAMEPERIODLASTYEAR` and `TOTALYTD`
on the `Date` table.

## Tools

Power BI Desktop · DAX · Power Query

## About me

I'm Md Rashadul Islam, a data analyst who builds Power BI and Looker Studio
dashboards with SQL and Python. Open to freelance dashboard and data analysis
projects.
