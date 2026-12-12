# Raw Data

This folder contains the original source assets tracked for the Maven Fuzzy Factory SQL Analytics project.

## Source file inventory

| File | Description |
|---|---|
| `maven_fuzzy_factory_data_dictionary.csv` | Dataset and field definitions |
| `orders.csv` | Order-level transaction data |
| `order_items.csv` | Individual items associated with orders |
| `order_item_refunds.csv` | Refund records for order items |
| `products.csv` | Product lookup/reference data |
| `website_sessions.zip` | Compressed website-session source data |

## Data handling

- Treat these files as source data; do not overwrite them with cleaned or aggregated outputs.
- Consult the data dictionary before interpreting fields.
- Extract `website_sessions.zip` locally when needed. Keep the original archive unchanged.
- Store derived datasets separately and label them clearly as processed outputs.
- Validate row counts, date ranges, nulls, keys, and relationships after loading data into PostgreSQL.

## Provenance note

The assets listed above were already tracked in this repository and have been organised into this folder. No new dataset or fabricated data has been added as part of this reorganisation.
