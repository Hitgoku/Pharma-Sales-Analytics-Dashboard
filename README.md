# Pharma Sales Analytics Dashboard | Power BI

## 1. Project Overview

This project focuses on developing an end-to-end **Pharmaceutical Sales Analytics Dashboard** using Microsoft Power BI.

The dashboard helps pharmaceutical business teams understand sales performance, monitor inventory levels, analyze drug shelf life and identify products at risk of expiry.

The objective is to transform data from different business areas into meaningful insights that support better sales decisions, inventory management and revenue planning.

## 2. Business Problem

Pharmaceutical companies manage large volumes of sales, product, inventory, supplier and sales representative data.

When this information is maintained separately, management may face challenges such as:

- Difficulty tracking sales performance across regions and products.
- Limited visibility into drug and manufacturer performance.
- Difficulty monitoring available inventory.
- Risk of financial losses due to expired pharmaceutical products.
- Challenges in planning sales and revenue based on available stock.

This dashboard aims to address these challenges through centralized reporting and interactive analysis.

## 3. Project Objectives

- Analyze overall pharmaceutical sales performance.
- Identify top-performing and underperforming drugs.
- Compare sales across categories and manufacturers.
- Analyze regional and sales representative performance.
- Monitor available inventory and stock movement indicators.
- Identify drugs approaching their expiry dates.
- Support inventory prioritization and revenue planning.
- Provide business-friendly insights through interactive dashboards.

## 4. Dataset Description

The project uses pharmaceutical sales and supporting business datasets.

| Dataset | Description |
|---|---|
| Pharma Sales 2022–2024 | Historical pharmaceutical sales transactions |
| Pharma Sales 2025 | Additional sales transaction data |
| LinkedDrugs | Drug details, categories and expiry dates |
| LinkedManufacturers | Manufacturer information |
| Supplier | Supplier information and delivery performance |
| Inventory | Drug stock levels and restocking information |
| Sales Agent | Sales representative details |

The two sales files contain matching column structures and are combined using Append in Power Query.

*Raw source files are not included in this public repository.*

## 5. Tools & Technologies

- **Power BI Desktop** – Dashboard development and reporting.
- **Power Query** – Data cleaning, transformation and consolidation.
- **DAX** – Business calculations and KPI development.
- **Data Modelling** – Relationships between sales and supporting business tables.
- **GitHub** – Project documentation and portfolio management.

## 6. Key Analysis Areas

### A. Sales Performance Analysis

- Category-wise sales analysis.
- Drug-wise sales performance.
- Yearly and monthly sales trends.
- Manufacturer-wise sales analysis.
- Region-wise sales performance.
- Sales representative performance.

### B. Inventory Analysis

- Total available stock.
- Sold stock.
- Returned stock.
- Available inventory monitoring.
- Stock-based analysis for business planning.

### C. Drug Shelf Life & Expiry Risk Analysis

Monitor drug expiry periods using three business thresholds:

- Expiry within 12 months.
- Expiry within 18 months.
- Expiry within 24 months.

Expiry risk flags help identify products requiring attention based on their remaining shelf life.

The analysis also considers available stock and revenue planning to support inventory prioritization.

## 7. Key Business Benefits

- Better visibility into pharmaceutical sales performance.
- Identification of high-performing products and regions.
- Improved inventory monitoring.
- Early identification of near-expiry products.
- Better coordination between sales and inventory planning.
- Data-driven support for revenue planning.

## 8. Project Files

```text
Pharma-Sales-Analytics-Dashboard/
│
├── README.md
├── PowerBI/
│   └── Pharma_Sales_Dashboard.pbix
│
├── Screenshots/
│   ├── Executive_Overview.png
│   ├── Sales_Analysis.png
│   ├── Inventory_Analysis.png
│   └── Expiry_Analysis.png
│
├── Data/
│   └── README.md
│
└── Documentation/
    ├── Business_Requirements.md
    ├── Data_Model.png
    └── KPI_DAX_Reference.md
```

## 9. Conclusion

This project demonstrates how Power BI can be used to convert pharmaceutical business data into actionable insights.

By combining sales performance, inventory monitoring and drug shelf life analysis, the dashboard supports better business visibility and more informed decision-making across sales and supply chain operations.

---

**Tools:** Microsoft Power BI | Power Query | DAX | Data Modelling | GitHub
