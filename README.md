# Airbnb Data Pipeline: AWS S3, Snowflake and dbt

An end-to-end data engineering project that loads Airbnb data from AWS S3 into Snowflake and transforms it with dbt using the medallion architecture.

## Architecture

1. Source: Airbnb bookings, hosts and listings data stored in an AWS S3 bucket
2. Warehouse: data loaded into Snowflake
3. Transformation: dbt models organised in three layers

## dbt layers

- Bronze: raw tables for bookings, hosts and listings
- Silver: cleaned and standardised versions of the same three tables
- Gold: a fact table and a one big table (OBT) built for analysis

## Tech stack

AWS S3, Snowflake, dbt, SQL, Git

## How to run

1. Install dbt with the Snowflake adapter
2. Add your own Snowflake connection details in a local profiles.yml (not included in this repo)
3. Run: dbt run

## Author

Ezhil Kumar Y
