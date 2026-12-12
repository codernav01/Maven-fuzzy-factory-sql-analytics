# Raw Data

This folder is the documented location for the original source datasets used in the Maven Fuzzy Factory SQL Analytics project.

## Existing source files in the repository root

The following files are already present in the repository root. They are intentionally preserved there to avoid duplicate copies of large datasets:

| Source file | Description |
|---|---|
| `orders.csv` | Order-level transaction data |
| `order_items.csv` | Individual items associated with orders |
| `order_item_refunds.csv` | Refund records for order items |
| `products.csv` | Product lookup/reference data |
| `website_sessions.zip` | Compressed website-session source data |
| `maven_fuzzy_factory_data_dictionary.csv` | Dataset and field definitions |

## Data handling notes

- Keep source data unchanged; perform transformations in SQL queries or separate analytical outputs.
- Do not replace raw files with cleaned or aggregated versions.
- Extract `website_sessions.zip` locally when needed. Keep the original archive as the source copy.
- Check the data dictionary before interpreting column names and business metrics.
- Add any additional raw source files to this folder only when they are genuinely part of the project.

## Data provenance

These datasets are already tracked in the repository. This folder documents and provides a clear landing location for future source-data additions; it does not claim that new source files have been imported.
