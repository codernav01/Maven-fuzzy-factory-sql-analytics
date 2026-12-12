# SQL

This folder contains the SQL implementation for the Maven Fuzzy Factory analytics project.

## Files

- `Maven_Fuzzy_Factory_SQL_Project.sql` — master PostgreSQL project script.
- `.gitignore` — SQL workspace ignore rules for locally extracted or generated files.

## Script coverage

The master script is organised into these sections:

1. Database schema and table definitions (DDL)
2. Data loading
3. Joins and subqueries
4. Window functions and CTEs
5. Stored procedures and triggers
6. Indexing and performance optimisation

## Run guidance

1. Use PostgreSQL.
2. Review the source schema and data dictionary in [../Raw Data/](../Raw%20Data/).
3. Prepare/load the source datasets into the database before running dependent analysis statements.
4. Execute the script in logical sections and validate row counts, keys, and relationships.
5. Keep locally extracted files and temporary outputs out of version control unless they are intentionally part of the deliverable.

**Note:** The script documents the project workflow. Successful execution and analytical results should be claimed only after running it against the intended database and validating the outputs.
