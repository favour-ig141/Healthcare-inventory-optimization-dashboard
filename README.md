# Pharmacy Inventory Analysis Dashboard

## Project Overview

This project uses Microsoft Excel to analyse pharmacy inventory information, focusing on stock movement, expiry exposure, dead-stock indicators and stock distribution across branches.

The objective is to demonstrate how inventory reporting can help pharmacy operations teams identify products requiring attention and make better-informed inventory management decisions.

The project applies descriptive analysis and dashboard visualisation to pharmacy inventory information.

## Business Problem

Pharmacies must maintain product availability while controlling inventory costs and reducing the risk of products remaining in stock until expiry.

Limited inventory visibility can make it difficult to identify:

- Products approaching expiry.
- Slow-moving or dead stock.
- Uneven stock distribution across branches.
- Changes in recorded stock consumption.
- Products that may require closer inventory monitoring.

This project explores how structured inventory reporting can help address these challenges.

## Project Objectives

The analysis focuses on:

- Reviewing available stock-in, stock-out and stock-balance information.
- Identifying products with potential expiry exposure.
- Highlighting products classified as dead stock.
- Comparing stock distribution across branches.
- Examining recorded consumption patterns.
- Categorising products according to expiry-risk indicators.

## Tools and Techniques

- Microsoft Excel
- PivotTables
- Excel charts
- Dashboard development
- KPI reporting
- Inventory categorisation
- Descriptive analysis

## Key Findings

The existing dashboard documentation reports the following observations:

### 1. Expiry Exposure

Panadol was identified as the product with the highest reported expiry exposure, valued at approximately $5.8K.

### 2. Dead Stock

Augmentin was identified as having the highest reported dead-stock value, at approximately $24K.

### 3. Branch Distribution

The main branch accounted for approximately 55% of recorded dispensed stock.

### 4. Consumption Pattern

January accounted for approximately 12% of recorded consumption.

### 5. Stock Movement

The dashboard reports increased stock movement towards the end of the year.

This observation may warrant further investigation using longer-term demand and sales records.

**Currency note:** The monetary values are written in US dollars in the existing dashboard documentation. The currency and scale should be checked against the underlying source data before the figures are used for financial decisions.

## Analytical Interpretation

The findings highlight several areas that may require operational attention:

- Products with high expiry exposure may require closer batch-level monitoring.
- Products with limited movement may require review before additional procurement.
- Branch-level stock distribution should be compared with actual demand.
- Consumption patterns should be examined over a sufficiently long period before replenishment policies are changed.

## Recommendations

Based on the reported findings, pharmacy management could consider:

- Monitoring batches approaching expiry.
- Reviewing slow-moving products before placing additional orders.
- Evaluating stock redistribution between branches where appropriate.
- Introducing consistent inventory review procedures.
- Developing evidence-based reorder thresholds using historical consumption and supplier lead-time data.
- Maintaining accurate batch and expiry records.

These recommendations are proposed actions and should not be interpreted as measured improvements already achieved by the dashboard.

## Dashboard Preview

![Pharmacy Inventory Analysis Dashboard](greenlife_inventory_dashboard.PNG)

## Limitations

- The project uses prepared inventory information rather than a demonstrated, comprehensive historical sales dataset.
- The available analysis does not establish a validated demand forecasting model.
- Reorder thresholds and quantities have not been validated against complete historical consumption and supplier lead-time information.
- Warehouse capacity standards have not been established.
- Expiry exposure and dead-stock indicators should not automatically be interpreted as realised financial losses.
- The underlying workbook and source dataset are not currently included in the public repository.
- The currency and scale of the reported monetary figures require confirmation.

## Project Outcome

This project demonstrates how Excel-based inventory reporting can be used to identify potential expiry exposure, dead-stock indicators and stock-distribution patterns in a pharmacy environment.
