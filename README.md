# FinSight Financial Analytics: Power BI Profit & Loss Project

A Power BI financial analytics project for **FinSight Distribution & Consumer Products Ltd.**, a mid-sized Nigerian FMCG distributor with 8 branches. It builds a monthly P&L, compares 2024 with 2025, and explains why revenue grew while profit did not.

Team project (Group 60).

## Business problem

Revenue rose sharply from 2024 to 2025, but margins compressed and profit before tax did not improve.

**Central question:** why hasn't profit increased at the same rate as revenue?

## Team and my role

| Group | Responsibility | Member |
|---|---|---|
| 1 | Data preparation and modelling | ODEWALE RACHAEL ABIMBOLA |
| 2 | Data analysis and business intelligence | [Names] |
| 3 | Dashboard, visualization and presentation | IGUNMA UYIOGHOSA |

**My role (Group 3):** I planned the dashboard layout, chose the visuals for each insight, built and formatted the report pages and slicers, and organised the presentation of the team's findings. [Adjust this to what you actually did.]

## Tools used

| Tool | Function in this project |
|---|---|
| Microsoft Excel | Source workbook: transactions, dimension tables, data dictionary and case brief |
| Power Query | Data cleaning and type conversion |
| Power BI Desktop (model) | Star schema, relationships and the DAX date table |
| DAX | Measures for P&L, margins, year-over-year comparisons and cost ratios |
| Power BI Desktop (report) | P&L matrix, executive dashboard, expense drivers and branch analysis |
| GitHub | Hosting and version control |

## Dataset

About 4,500 transactions from 1 January 2024 to 31 December 2025, in a star schema:

- **Fact table:** `FactFinancialTransactions`
- **Dimensions:** `DimAccount`, `DimBranch`, `DimDepartment`, `DimCostCentre`
- **Date table:** built in DAX and related to `TransactionDate`

Source: [name the case study or course the dataset comes from].

![Data model](screenshots/data_model.png)

## Data preparation (Power Query)

- Converted `TransactionDate` and `OpeningDate` to Date, and `AmountNGN` to a currency type.
- Removed unused columns (`Description`, `TransactionReference`) and left out the duplicate `ChartOfAccounts_PL` sheet.
- Added `PLGroupClean` and `PLGroupSortFixed` so the P&L groups are unique and sort correctly.
- 96 transactions have no department and 58 have no cost centre. They appear as (Blank) in department and cost-centre views.

## Key measures

`Revenue`, `COGS`, `Gross Profit`, `Gross Margin %`, `Operating Expenses`, `Opex % of Revenue`, `Operating Profit`, `Profit Before Tax`, `PBT Margin %`, `Revenue PY`, `Revenue YoY %`, `P&L Amount`, `P&L YoY Change`, `Total Cost`, `Cost % of Revenue`, `PL Value`.

## Report pages




![Branch and Department](screenshots/05_branch_and_department.png)
