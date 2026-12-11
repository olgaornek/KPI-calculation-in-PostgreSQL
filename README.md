# KPI-calculation-in-PostgreSQL
This repository presents the process of organizing 5 tables into a Star Schema in the Gold layer of a Medallion Architecture, followed by the computation and validation of 13 KPIs, which is part of the "TTC Route and Price Optimization" capstone project.

## Star Schema
The process of organizing 5 tables into a Star Schema in the Gold layer of a Medallion Architecture includes a Referential Integrity (RI) Check, which ensures every foreign key—such as route_id, trip_id, and trip_stop_sequence_id in the fact table links correctly to a primary key in its dimension table, and a Cardinality Check, which ensures that all designated primary keys within the dimension tables are unique. It also includes creating a composite key for the gold.dim_stop dimension table.

## KPIs calculation and validation
The validation process checks that the KPI math is right and compares the results for a sample route (route_id = 74817) against expected benchmark numbers. It also makes sure all values make sense, such as having no negative costs or negative trip counts. Finally, it compares the row counts in the Gold and Silver tables to ensure no data was lost or duplicated during the final steps.

