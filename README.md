# MIN-MAX INVENTORY MANAGEMENT SYSTEM & POWER BI DASHBOARD

## Project Documentation

---

# Overview

This project is an integrated Inventory Management and Business Intelligence solution designed to automate stock analysis, monitor inventory performance, and support data-driven decision making.

The system combines:

* Excel-based Min-Max Inventory Management
* Automated data imports from OMNIX
* VBA automation
* Power Query data transformation
* Interactive Power BI dashboards

The primary objective is to eliminate manual stock analysis while providing management with accurate, real-time inventory insights.

---

# Project Architecture

```
                OMNIX ERP System
                      │
      ┌───────────────┴────────────────┐
      │                                │
Stock Valuation Export         Transaction History Export
        (.csv)                         (.csv/.xlsx)
      │                                │
      └───────────────┬────────────────┘
                      │
             VBA Cleaning Macro
                      │
              Standardised Data
                      │
              Power Query Refresh
                      │
        MIN_MAX_DASHBOARD_PILOT.xlsx
                      │
        ┌─────────────┴─────────────┐
        │                           │
     MIN_MAX Sheet            Dashboard Tables
        │                           │
        └─────────────┬─────────────┘
                      │
                 Power BI Dashboard
```

---

# System Components

## 1. MIN_MAX Sheet (Core System)

The **MIN_MAX** worksheet is the heart of the entire inventory management system.

It contains:

* Master stock list
* Min-Max inventory settings
* Safety stock calculations
* Reorder calculations
* Stock health monitoring
* Inventory planning data

All downstream reporting depends on the accuracy of this sheet.

**Do not delete or rename this worksheet.**

---

## 2. Stock Valuation Import

Source:

OMNIX

Export:

```
Stock_Valuation_By_Stock_Code.csv
```

Contains:

* Current stock quantities
* Balance values
* Standard values
* Warehouse stock information

Purpose:

Provides current inventory valuation used throughout the dashboard.

---

## 3. Transaction History Import

Source:

OMNIX

Export:

```
trans_history.csv
(or trans_history.xlsx)
```

Contains:

* Stock issues
* Stock receipts
* Usage history
* Transaction dates
* Movement quantities

Purpose:

Used to calculate:

* Stock velocity
* Monthly usage
* Average consumption
* Inventory trends

---

## 4. VBA Cleaning Macro

Before importing into the dashboard, both OMNIX exports are processed by a VBA macro.

The macro:

* Removes unnecessary rows
* Deletes duplicate headers
* Standardises column names
* Formats dates
* Removes blank records
* Converts data into import-ready tables

This ensures that Power Query always receives clean and consistent data.

---

## 5. Power Query

Power Query automatically:

* Imports cleaned data
* Merges datasets
* Creates relationships
* Calculates derived fields
* Loads refreshed tables into Excel

No manual editing of imported tables should be performed.

---

## 6. Power BI Dashboard

Power BI connects to the processed Excel workbook to create an interactive dashboard for management.

The dashboard includes:

### Inventory KPIs

* Total Stock Value
* Total Inventory
* Number of Active Stock Codes
* Overstock Value
* Understock Value
* Stock Health
* Inventory Accuracy

---

### Operational KPIs

* Stock Velocity
* Monthly Usage
* Average Consumption
* Days of Inventory
* Inventory Turnover
* Reorder Alerts
* Critical Stock Alerts

---

### Management Visualisations

* Executive KPI Cards
* Inventory Trend Analysis
* ABC Classification
* Pareto Charts
* Warehouse Analysis
* Stock Group Performance
* Supplier Analysis
* High Value Inventory
* Slow Moving Stock
* Dead Stock
* Inventory Heat Maps

---

# Monthly Update Procedure

Follow this process each month:

### Step 1

Export:

* Stock Valuation
* Transaction History

from OMNIX.

---

### Step 2

Replace the existing source files with the latest exports.

---

### Step 3

Run the VBA Cleaning Macro.

This prepares the data for import.

---

### Step 4

Refresh all Power Query queries inside the Excel workbook.

```
Data
→ Refresh All
```

---

### Step 5

Verify that:

* Row counts are correct
* No blank headers exist
* Dates imported correctly
* Stock codes match

---

### Step 6

Save the workbook.

---

### Step 7

Open Power BI.

Select:

```
Refresh
```

The dashboard will automatically update using the latest processed data.

---

# Important Notes

## Do NOT edit

* Imported Power Query tables
* Data Model tables
* VBA code
* Query structure

unless modifications are required by the system administrator.

---

## Always update

Only these source files:

* Stock Valuation export
* Transaction History export

---

## Backups

Before every monthly refresh:

Create a backup copy of the workbook.

Recommended naming format:

```
MIN_MAX_DASHBOARD_YYYY_MM.xlsx
```

Example:

```
MIN_MAX_DASHBOARD_2026_06.xlsx
```

---

# Data Flow Summary

```
OMNIX
    ↓
CSV Export
    ↓
VBA Cleaning
    ↓
Power Query
    ↓
MIN_MAX Sheet
    ↓
Dashboard Tables
    ↓
Power BI
    ↓
Management Reports
```

---

# Future Enhancements

Planned improvements include:

* Automatic folder monitoring for new OMNIX exports
* One-click refresh using VBA
* Automated email reporting
* Supplier performance dashboard
* Purchase recommendation engine
* Forecasting using historical consumption
* Seasonal demand analysis
* EOQ (Economic Order Quantity) calculations
* Service level optimisation
* Automated replenishment recommendations
* Power BI Service deployment with scheduled refresh
* Mobile-friendly dashboard views

---

# Project Owner

**Inventory Management & Business Intelligence Solution**

Developed to support proactive inventory management, improve stock visibility, optimise working capital, and enable faster, data-driven operational decisions.

Version: **1.0**

Last Updated: **June 2026**
