# Global Electronics Retailer Dashboard (Power BI)

A 6-page Power BI report for a global electronics retailer (2016–2021),
covering sales, profit, customers, orders and products with year-over-year
comparisons, a dynamic Top N product view and an AI insights page.

![Executive Overview](images/01-executive-overview.png)

## Report pages

| Page | What it shows |
| --- | --- |
| **Executive Overview** | Total sales, profit, margin, orders and customers with YoY change, top products, sales by category and country, YTD trend |
| **Sales Performance** | Units sold, average order value, YTD sales and profit, sales vs previous year, quarterly sales |
| **Product Analysis** | Top profitable brand, average selling price, profit margin by category, sales by subcategory, top and bottom 10 products |
| **Customer Analysis** | Customers by age group and country, top customers by sales and orders, average customer value |
| **Geographic Analysis** | Sales and profit by continent, country, state and city |
| **AI Insights** | Key influencers on profit margin, decomposition tree for profit, smart narrative and anomaly detection |

| Sales Performance | Product Analysis |
| --- | --- |
| ![Sales Performance](images/02-sales-performance.png) | ![Product Analysis](images/03-product-analysis.png) |
| **Customer Analysis** | **Geographic Analysis** |
| ![Customer Analysis](images/04-customer-analysis.png) | ![Geographic Analysis](images/05-geographic-analysis.png) |
| **AI Insights** | |
| ![AI Insights](images/06-ai-insights.png) | |

## Key insights

- **$55.8M sales and $32.7M profit (58.6% margin)** from 26,326 orders and
  11,887 customers; sales grew 12.1% year over year.
- **The United States is the largest market:** $29.9M in sales and 53.6% of
  profit.
- **Computers lead every view:** 34.6% of sales and 34.5% of profit.
- **Customers aged 56+ bring in about half of sales** ($29M), more than all
  other age groups combined.
- **AI insights:** profit margin is highest for Digital SLR Cameras and Music,
  Movies and Audio Books; sales fell 29.39% in the 85 days from
  17 Dec 2019.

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

Power BI Desktop · DAX · Power Query · Key influencers · Decomposition tree ·
Smart narrative · Anomaly detection

## About me

I'm Md Rashadul Islam, a data analyst who builds Power BI and Looker Studio
dashboards with SQL and Python. Open to freelance dashboard and data analysis
projects.
