# Accessing PostgreSQL Database and Basic SQL Commands

This guide explains how to connect to a PostgreSQL database running in a Docker container and perform basic SQL operations to view tables and data.

## 1. Access the PostgreSQL Database Container

To connect to the PostgreSQL database running in your Docker container, use `docker exec` to enter the container’s interactive shell.

```bash
docker exec -it <container_name> psql -U <username> -d <database>
```
Replace `<container_name>` with your PostgreSQL container name (e.g., mfa_db).

Replace `<username>` and `<database>` with your PostgreSQL username and database name (e.g., postgres).

Example from mfa_service would be:
```bash
docker exec -it mfa_db psql -U postgres -d transcendence
```

## 2. Listing tables and its columns in the Database

Below are some commands with its description

`\dt` : Displays the schema, table names, types etc.

`\d  <table_name>` : to view the columns, data types and constraints for a specific table

## 3. Query Data from a Table

To see the data stored in a specific table, use SELECT statement:

```sql
SELECT * FROM <table_name>;
```

## 4. Exit the `psql` Shell

`\q` : to exit PostgreSQL shell
