# LuxurStay Hotels - Service Operations & Customer Satisfaction Analysis

An end-to-end PostgreSQL data cleaning and operational analytics project evaluating room service response times and customer satisfaction across **LuxurStay Hotels** branches worldwide.

## Business Context

LuxurStay Hotels operates business and leisure properties across global regions (`EMEA`, `NA`, `LATAM`, and `APAC`). Following reports of slow room service fulfillment and a decline in guest satisfaction below the company's **4.5 / 5.0** target benchmark, this analysis audits branch metadata, measures response durations by service category, and isolates underperforming branch-service combinations.

## Repository Structure

```text
├── notebooks/
│   └── hotel_operations_analysis.ipynb   # PostgreSQL queries for cleaning and operational analysis
└── README.md
```

## Database Schema

The analysis uses three relational tables in PostgreSQL (scoped to service requests with recorded customer feedback ratings):

| Table | Columns | Description |
| :--- | :--- | :--- |
| **`branch`** | `id` (int, PK), `location` (text/string), `total_rooms` (int), `staff_count` (int), `opening_date` (int), `target_guests` (text/string) | Hotel branch attributes, capacity, staffing, and primary guest segment |
| **`service`** | `id` (int, PK), `description` (string) | Service categories offered to guests (e.g., `Meal`, `Laundry`) |
| **`request`** | `id` (int, PK), `service_id` (int, FK), `branch_id` (int, FK), `time_taken` (int), `request_time` (string), `rating` (int) | Customer service tickets with fulfillment duration and satisfaction rating |

## Analytical Workflow

### 1. Branch Metadata Cleaning & Standardization (`clean_branch_data`)
Validates and normalizes raw records in the `branch` table using regex type guards, string normalization, and domain-specific imputation rules:

| Column | Validation & Cleaning Rules |
| :--- | :--- |
| **`id`** | Unique hotel identifier (non-null primary key). |
| **`location`** | Standardized to `'EMEA'`, `'NA'`, `'LATAM'`, or `'APAC'`; missing or invalid entries are imputed as `'Unknown'`. |
| **`total_rooms`** | Constrained to integers between `1` and `400`; missing, non-
