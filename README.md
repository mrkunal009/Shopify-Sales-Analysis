# Shopify Sales & Customer Analytics Dashboard

An interactive sales analytics project built using **Microsoft Power BI, DAX, and Shopify sales data** to analyze transaction performance, customer purchasing behavior, product performance, payment methods, and regional sales.

## Project Overview

This project analyzes Shopify sales data from the United States for the period **March 18–24, 2025**.

The dashboard provides an overview of sales performance and customer behavior through interactive KPIs, time-based trends, geographic analysis, product categories, and payment gateway analysis.

### Key Performance Indicators

| KPI | Value |
|---|---:|
| Total Sales (before tax) | $4,180,874 |
| Total Quantity Sold | 7,534 |
| Total Customers | 4,431 |
| Repeat Customers | 2,039 |
| Single-Order Customers | 2,392 |
| Repeat Customer Rate | 46% |
| Average Order Value (row-level average) | $562.60 |
| Average Sales per Customer | $943.60 |
| Purchase Frequency | 1.68 |

*Note: These figures are reported by the project's KPI documentation. Average sales per customer is calculated over the one-week dataset period and should not be interpreted as true customer lifetime value.*

## Dashboard Features

The Power BI dashboard includes two report pages:

### 1. Shopify Analysis

- Overall sales performance monitoring.
- Sales trends by date.
- Hourly sales analysis.
- Geographic sales distribution across US states and cities.
- Product type performance.
- Payment gateway analysis.
- Dynamic KPI and measure selection.

### 2. Details Tab

- Detailed transaction-level reporting.
- Order-level information.
- Drill-through analysis.

## Technology Stack

| Technology | Purpose |
|---|---|
| Microsoft Power BI | Interactive dashboard development |
| DAX | KPI calculations and dynamic measures |
| CSV | Sales dataset |
| Data Analytics | Sales and customer behavior analysis |
| GitHub | Project documentation and version control |

## Dataset Information

- **Records:** 7,431
- **Geography:** United States
- **Reporting Period:** March 18–24, 2025
- **Currency:** USD
- **Product Categories:** 14
- **Payment Gateways:** 5
- **States/Provinces:** 49

The dataset includes transaction dates, product types, quantities, sales amounts, payment gateways, geographic information, and customer identifiers.

Direct customer names and postal ZIP codes are excluded from the prepared public dataset.

## Key DAX Measures

Some of the main measures used in this project include:

### Net Sales

```dax
Net Sales =
SUM(shopify_sales[Subtotal Price])
```

### Total Quantity

```dax
Total Quantity =
SUM(shopify_sales[Quantity])
```

### Total Customers

```dax
Total Customers =
DISTINCTCOUNT(shopify_sales[Customer Id])
```

### Repeat Customers

```dax
Repeat Customers =
CALCULATE(
    COUNTROWS(VALUES(shopify_sales[Customer Id])),
    FILTER(
        VALUES(shopify_sales[Customer Id]),
        CALCULATE(
            DISTINCTCOUNT(shopify_sales[Order Number])
        ) > 1
    )
)
```

### Repeat Rate

```dax
Repeat Rate =
DIVIDE(
    [Repeat Customers],
    [Total Customers]
)
```

### Average Sales per Customer

```dax
Life Time Value =
DIVIDE(
    [Net Sales],
    [Total Customers]
)
```

*The final measure is a period-specific average sales-per-customer metric, not a true lifetime value calculation.*

Additional DAX measures, calculated columns, and dynamic titles are documented in the KPI and DAX guide.

## Business Questions Addressed

1. How much net sales revenue was generated?
2. How many units were sold?
3. How many customers made repeat purchases?
4. What is the repeat customer rate?
5. Which product types contribute to sales?
6. How does sales performance change over time?
7. During which hours do customers make purchases?
8. Which US states and cities contribute to sales?
9. Which payment gateways are used by customers?
10. How can transaction-level details be explored?


## How to Use

1. Download the Power BI report from this repository.
2. Install Microsoft Power BI Desktop.
3. Open the `.pbix` file.
4. If prompted, configure the dataset source.
5. Explore the dashboard pages, filters, KPIs, and drill-through functionality.

## Project Documentation

- **KPI and DAX Guide:** Definitions, calculations, and dynamic measure logic.
- **Power BI Dashboard:** Interactive visualization and reporting.
- **Dataset:** Sales transaction data, subject to public-release privacy checks.

## Skills Demonstrated

- Data Analysis
- Business Intelligence
- Microsoft Power BI
- DAX Measures
- KPI Development
- Customer Segmentation
- Sales Performance Analysis
- Data Visualization
- Business Reporting

## Future Improvements

- Add SQL-based sales analysis.
- Add customer retention and cohort analysis.
- Develop deeper product profitability analysis.
- Add more detailed business recommendations.
- Improve dashboard documentation and visual presentation.

## Author

Kunal Kumar

Data Analyst | Power BI | SQL | Excel | Data Visualization

GitHub: [@mrkunal009](https://github.com/mrkunal009)

---

*This project is intended for educational, analytical, and portfolio demonstration purposes.*
