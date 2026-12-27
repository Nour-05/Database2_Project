# Movie Rental Data Warehouse and ETL

A dimensional data warehouse for the MySQL [Sakila](https://dev.mysql.com/doc/sakila/en/) sample database, loaded by a Python ETL pipeline. Sakila is built for daily transactions; this warehouse reorganizes its data for analysis of rentals, revenue and inventory.

## Tech stack

Python, pandas, SQLAlchemy, PyMySQL, MySQL, Jupyter Notebook

## Schema

A fact constellation with 3 fact tables and 5 dimension tables.

| Fact table | One row per | Measures |
|---|---|---|
| `fact_rental` | rental | `rental_duration`, `late_return_flag` |
| `fact_payment` | payment | `amount` |
| `fact_inventory` | inventory item | `availability_flag`, `rental_frequency` |

Dimensions: `dim_customer`, `dim_film`, `dim_store`, `dim_staff`, `dim_date`

Film and store are linked through `fact_inventory`. To analyze payments by film or store, join `fact_payment` to `fact_rental` on `rental_id`, then to `fact_inventory` on `inventory_id`.

![Schema diagram](diagram_v3.png)

## ETL pipeline

1. **Extract:** read the source tables from Sakila.
2. **Transform:** build the dimensions, calculate rental duration, late returns (over 3 days), rental frequency and availability.
3. **Load:** write the tables to the `movie_dw` database, replacing any existing ones.

## Business questions

- Which films are rented most often?
- Which stores and customers generate the most revenue?
- Which staff members process the most transactions?
- Which films are returned late most often?

The queries are in [`DB2 report.pdf`](DB2%20report.pdf).

## Run locally

1. Install MySQL and load the [Sakila sample database](https://dev.mysql.com/doc/sakila/en/sakila-installation.html).
2. Create the warehouse database:

   ```sql
   CREATE DATABASE movie_dw;
   ```

3. Install the Python packages:

   ```bash
   pip install pandas sqlalchemy pymysql notebook
   ```

4. Open `db.ipynb`, set your MySQL username and password in the first code cell, and run all cells.

## Author

Nour Ayman Aldahleh
