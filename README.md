# Maven Fuzzy Factory — SQL Analytics

An end-to-end e-commerce analytics project built with PostgreSQL and the Maven Fuzzy Factory dataset. The repository contains the master SQL workflow, original source data, visual evidence, and supporting project documentation.

## Repository structure

| Folder | Contents |
|---|---|
| [SQL/](SQL/) | Master SQL project script, SQL-specific ignore rules, and SQL workflow notes |
| [Raw Data/](Raw%20Data/) | Original CSV datasets, compressed website-session source, and data dictionary |
| [Screenshots/](Screenshots/) | Existing screenshots documenting project work |
| [Project Documentation/](Project%20Documentation/) | Supporting project notes and documentation |

## Quick links

- [Master SQL project](SQL/Maven_Fuzzy_Factory_SQL_Project.sql)
- [Raw data inventory](Raw%20Data/README.md)
- [Screenshot inventory](Screenshots/README.md)
- [SQL folder guide](SQL/README.md)
- [Project documentation](Project%20Documentation/README.md)

## Project workflow

1. Review the data dictionary and source files in **Raw Data/**.
2. Read the database setup, table definitions, data-loading guidance, and analysis workflow in **SQL/**.
3. Run the master SQL script in a PostgreSQL environment after preparing/loading the source tables.
4. Use the screenshots in **Screenshots/** as the repository's existing visual evidence.

## Data and evidence integrity

- Files in **Raw Data/** are source assets; keep them unchanged.
- The SQL script is the project's authored query/workflow file.
- Screenshots are retained with their original filenames. Their exact contents have not been relabelled or reinterpreted.
- Document analytical findings only when they are supported by executed queries and verifiable output.
