# KPI-calculation-in-PostgreSQL
This repository presents the process of organizing 5 tables into a Star Schema in the Gold layer of a Medallion Architecture, followed by the computation and validation of 13 KPIs, which is part of the "TTC Route and Price Optimization" capstone project.

## Star Schema
The process of organizing 5 tables into a Star Schema in the Gold layer of a Medallion Architecture includes a Referential Integrity (RI) Check, which ensures every foreign key—such as route_id, trip_id, and trip_stop_sequence_id in the fact table links correctly to a primary key in its dimension table, and a Cardinality Check, which ensures that all designated primary keys within the dimension tables are unique. It also includes creating a composite key for the gold.dim_stop dimension table.

## KPIs calculation and validation
The validation process verifies calculated KPIs through a logic check against external benchmark values on a targeted sample (route_id = 74817) and an aggregation accuracy check to confirm sound KPI math. Range checks verify that individual fields stay within logical boundaries, such as avoiding negative operational costs or negative trip counts. Finally, record count checks compare Gold table row counts against Silver table row counts to confirm that no rows were lost or duplicated during final transformations.

