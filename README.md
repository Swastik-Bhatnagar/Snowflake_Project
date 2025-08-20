📌 Snowflake Data Pipeline Project (Case Study: PacificRetail)

<img width="1403" height="778" alt="image" src="https://github.com/user-attachments/assets/8a5430ca-e78e-4e65-a70d-feb04d47ad92" />


I worked on a hands-on Snowflake case study project simulating an e-commerce company, PacificRetail, to address real-world data engineering challenges such as data silos, slow reporting, scalability issues, and data quality gaps.

🔹 What I Built

Implemented a multi-layer Snowflake architecture (Bronze–Silver–Gold) for structured data processing.
Ingested multiple data sources: customer data (CSV), product catalog (JSON), and transaction logs (Parquet).
Designed stored procedures and scheduled tasks for automated data transformations, standardization, and quality checks.
Created business-ready views such as:
Daily Sales Analysis – tracking sales, revenue, and transaction trends.
Customer–Product Affinity – analyzing purchase frequency, spending, and loyalty patterns.

Following are the links:
External stage creation :https://app.snowflake.com/hufasdu/xbb29530/w1NohxlPMnGS#query

Creating DB Bronze Schema :https://app.snowflake.com/hufasdu/xbb29530/w1rd78hYFsbz#query

Loading data in Bronze : Customer :https://app.snowflake.com/hufasdu/xbb29530/w1HEOQj9IqTU#query
                         Product :https://app.snowflake.com/hufasdu/xbb29530/w3YraZhM5qp7#query
                         Orders :https://app.snowflake.com/hufasdu/xbb29530/w3IgMpFZvwVA#query
                         
Loading data in Silver :  https://app.snowflake.com/hufasdu/xbb29530/wY8DbLjH5yB#query

Created stream in Snowflake to capture table changes : https://app.snowflake.com/hufasdu/xbb29530/w28E2C7aERNw#query

Created a Snowflake stored procedure and scheduled task that automatically merges incoming customer change data from the bronze layer into the silver layer every 4 hours, applying standardization, validation, and upserts : https://app.snowflake.com/hufasdu/xbb29530/wvk8YRyAFtP#query

Created a stored procedure and scheduled task in Snowflake that automatically merges product changes from the bronze stream into the silver product table every 4 hours, performing validations (price, stock, rating) and applying upserts : https://app.snowflake.com/hufasdu/xbb29530/w3HzSDvbKsNz#query

Defined a stored procedure and scheduled task in Snowflake that continuously merges new or updated order records from the bronze stream into the silver orders table every 2 hours, ensuring only valid transactions (non-null IDs and positive amounts) are upserted : https://app.snowflake.com/hufasdu/xbb29530/w1AG3incdv2b#query


Created the gold schema, triggering all ingestion and merge tasks for customer, product, and order data, and then verifying the silver-layer tables, effectively orchestrating the end-to-end pipeline run : https://app.snowflake.com/hufasdu/xbb29530/w1XtjLnW5BM3#query

Created a view that delivers daily sales insights by combining orders, products, and customers, showing total sales, transaction counts, and average prices at the product and customer level : https://app.snowflake.com/hufasdu/xbb29530/w2namxaqDg6V#query

Finally created a view that analyzes monthly customer–product affinity, showing purchase frequency, spend patterns, and engagement timelines to understand buying behavior : https://app.snowflake.com/hufasdu/xbb29530/w23CbU6R39u0#query
