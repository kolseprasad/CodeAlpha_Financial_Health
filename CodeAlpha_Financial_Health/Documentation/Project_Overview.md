# Financial Health Dashboard

## 1. Project Overview

The Financial Health Dashboard is an interactive Power BI report developed as part of the CodeAlpha internship. The project provides a consolidated view of financial performance and helps review revenue, profitability, financial position, cash flow, budget performance, and future revenue trends.

## 2. Project Objective

The main objective is to transform monthly financial data into a clear and interactive dashboard that supports financial analysis and performance monitoring.

The report focuses on:

- Income statement analysis
- Balance sheet analysis
- Cash flow analysis
- Profitability trends
- Budget versus actual revenue
- Revenue forecasting

## 3. Tools & Technologies

- Power BI Desktop
- CSV dataset
- DAX
- Power BI time-series forecasting

## 4. Dataset

The project uses a structured monthly financial dataset containing 36 reporting periods from January 2023 to December 2025.

The dataset includes information related to:

- Revenue
- Cost of goods sold
- Gross profit
- Operating expenses
- Operating profit
- Interest expense
- Tax expense
- Net profit
- Cash
- Accounts receivable
- Inventory
- Fixed assets
- Total assets
- Accounts payable
- Short-term debt
- Long-term debt
- Total liabilities
- Equity
- Operating, investing, and financing cash flow
- Budget revenue
- Budget expenses
- Budget profit

## 5. Dashboard Components

### KPI Cards
The dashboard provides high-level financial indicators through KPI cards:

- Total Revenue
- Total Net Profit
- Gross Profit
- Total Assets
- Net Cash Flow
- Net Profit Margin

### Income Statement & Profitability Trend

The report compares Revenue, Gross Profit, and Net Profit over time to provide a clear view of financial performance and profitability movement.

### Balance Sheet

The Balance Sheet visual compares:

- Total Assets
- Total Liabilities
- Equity

This provides an overview of the company's financial position across reporting periods.

### Cash Flow Analysis

Cash flow is reviewed through:

- Operating Cash Flow
- Investing Cash Flow
- Financing Cash Flow

This helps identify the major sources and uses of cash.

### Budget vs Actual Revenue

Actual monthly Revenue is compared with Budget Revenue to identify differences between planned and achieved revenue.

### Net Profit Margin

Net Profit Margin is included as a profitability KPI to evaluate net profit relative to revenue.

### Revenue Forecast

A Power BI time-series forecast is applied to the monthly Revenue trend to provide a forward-looking view of expected revenue.

## 6. Key Analysis Areas

The dashboard enables users to review:

- Overall revenue performance
- Profitability movement
- Asset and liability position
- Cash flow movement
- Budget performance
- Net profit margin
- Expected future revenue direction

## 7. Forecasting

The Revenue trend uses Power BI forecasting with a six-period forecast horizon and a 95% confidence interval.

## 8. Conclusion

The Financial Health Dashboard presents key financial information in a single interactive report. It combines historical performance analysis with budget comparison and forecasting to provide a practical view of financial health.

## 9. Project Structure

- `Dataset/` – Source financial dataset
- `Documentation/` – Project documentation and data dictionary
- `PowerBI/` – Power BI report file
- `Screenshots/` – Final report screenshots
