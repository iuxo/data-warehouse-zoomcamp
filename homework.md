# [Homework](https://github.com/DataTalksClub/data-engineering-zoomcamp/blob/main/cohorts/2026/03-data-warehouse/homework.md)
1. What is count of records for the 2024 Yellow Taxi Data?
20,332,093
2. Write a query to count the distinct number of PULocationIDs for the entire dataset on both the tables. What is the estimated amount of data that will be read when this query is executed on the External Table and the Table?
SELECT COUNT(DISTINCT(PULocationID)) FROM zoomcamp.external_table

SELECT COUNT(DISTINCT(PULocationID)) FROM zoomcamp.yellow_taxi_managed
0 MB for External
155.12 MB for Managed

3. Write a query to retrieve the PULocationID from the table (not the external table) in BigQuery. Now write a query to retrieve the PULocationID and DOLocationID on the same table. Why are the estimated number of Bytes different?
SELECT PULocationID FROM zoomcamp.yellow_taxi_managed

SELECT PULocationID, DOLocationID FROM zoomcamp.yellow_taxi_managed

BigQuery is a columnar database, and it only scans the specific columns requested in the query. Querying two columns (PULocationID, DOLocationID) requires reading more data than querying one column (PULocationID), leading to a higher estimated number of bytes processed.

4. How many records have a fare_amount of 0?
8,333
5. What is the best strategy to make an optimized table in Big Query if your query will always filter based on tpep_dropoff_datetime and order the results by VendorID (Create a new table with this strategy)
Partition by tpep_dropoff_datetime and Cluster on VendorID
6. Write a query to retrieve the distinct VendorIDs between tpep_dropoff_datetime 2024-03-01 and 2024-03-15 (inclusive)

Use the materialized table you created earlier in your from clause and note the estimated bytes. Now change the table in the from clause to the partitioned table you created for question 5 and note the estimated bytes processed. What are these values?

Choose the answer which most closely matches.
310.24 MB for non-partitioned table and 26.84 MB for the partitioned table
7. Where is the data stored in the External Table you created?
   IN GCP BUCKET
8. It is best practice in Big Query to always cluster your data:
    FALSE
9.  No Points: Write a SELECT count(*) query FROM the materialized table you created. How many bytes does it estimate will be read? Why?
0 bytes