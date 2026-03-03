# OLAP VS OLTP
| Feature                | OLTP (Online Transaction Processing) | OLAP (Online Analytical Processing) |
|------------------------|--------------------------------------|-------------------------------------|
| Purpose                | Manage day-to-day transactions       | Analyze large volumes of data      |
| Type of Queries        | Short, simple, frequent              | Complex, long-running              |
| Data Volume            | Current, small chunks                | Historical, large datasets         |
| Normalization          | Highly normalized                    | Often denormalized                 |
| Response Time          | Milliseconds                        | Seconds to minutes                 |
| Users                  | End users (clerks, customers)        | Data Analysts, managers                 |
| Example Use Case       | Banking system, e-commerce checkout  | Sales trend analysis, forecasting  |
| Database Example       | MySQL, PostgreSQL                    | Snowflake, Amazon Redshift         |

# Data Warehouse
* OLAP solution, used for reporting and data analysis
* contains meta data, summary data, raw data

# Big Query
* Serverless data warehouse
* Infra + software already included
* contains built in features for ML, geospatial analysis, and business intelligence
* Maximizes flexibility by separating the compute engine that analyzes your data from your storage

# Partition in BQ
Can partition a BQ table by partitioning by creation date (month). Greatly improving performance.

# Clustering
* Order is important,
* Usually improves filtering and aggregate queries