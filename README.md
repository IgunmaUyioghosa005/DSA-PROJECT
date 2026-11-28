# DSA-PROJECT

# Capstone Project Topic: FinSight Distribution & Consumer Products Ltd, a Power BI financial analytics project.

# FinSight Financial Analytics: Power BI Profit & Loss Project

A Power BI financial analytics project for **FinSight Distribution & Consumer Products Ltd.**, a mid-sized Nigerian FMCG distributor with 8 branches. It builds a monthly P&L, compares 2024 with 2025, and finds out why revenue grew but profit did not.

## Business problem

Revenue rose sharply from 2024 to 2025, but margins compressed and profit before tax did not improve.

**Central question:** why hasn't profit increased at the same rate as revenue? (Download here https://www.microsoft.com)

## Tools Used

| Tool | Function in this project |
|---|---|
| **Microsoft Excel** | Source of the data.  The workbook holds the transaction fact table, the four dimension tables, the data dictionary and the case brief. |
| **Power Query** | Data cleaning and preparation. It converted text dates to Date and amounts to Fixed decimal number, filled blank department and cost-centre keys with an "Unassigned" member, removed unused columns, and added the `PLGroupClean` and `PLGroupSortFixed` sort columns. |
| **Power BI Desktop (data model)** | Building the star schema. It links one fact table to the four dimension tables with one-to-many relationships, plus the date table. |
| **DAX** | The calculation layer. It created the Date table and the measures: Revenue, COGS, Gross Profit, Operating Profit, Profit Before Tax, margin percentages, year-over-year and month-over-month comparisons, and cost as a percentage of revenue. |
| **Power BI Desktop (report view)** | The visuals. It produced the P&L matrix, executive dashboard, expense-driver charts and the branch and department analysis, with slicers for year, quarter, branch, region and department. |
| **GitHub** | Hosting and version control. It stores the report file, the data, the documentation and the screenshots so others can review the work. |


## Dataset

About 4,500 transactions from 1 January 2024 to 31 December 2025, in a star schema:

- **Fact table:** `FactFinancialTransactions`
- **Dimensions:** `DimAccount`, `DimBranch`, `DimDepartment`, `DimCostCentre`
- **Date table:** built in DAX and related to `TransactionDate`

Source: [name the case study or course the dataset comes from].

********************************

## Data cleaning (Power Query)

- Converted `TransactionDate` and `OpeningDate` from text to Date, and `AmountNGN` to Fixed decimal number.
- Filled 96 blank `DepartmentID` and 58 blank `CostCentreID` values with an "Unassigned" member, so no transactions were lost.
- Removed unused columns (`Description`, `TransactionReference`) and the duplicate `ChartOfAccounts_PL` sheet.
- Added `PLGroupClean` and `PLGroupSortFixed` so the P&L matrix sorts correctly.

## Key DAX measures

`Revenue`, `COGS`, `Gross Profit`, `Gross Margin %`, `Operating Expenses`, `Operating Profit`, `Profit Before Tax`, `Revenue YoY %`, `Revenue MoM %`, `P&L Amount`, `P&L YoY Change`, `Total Cost`, `Cost % of Revenue`.




```
select
