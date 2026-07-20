# R-GLAB 385.4.2 — Inserting Data into MYSQL from Python

## Description

This lab demonstrates how to perform basic CRUD (Create, Read, Update, Delete) operations on a MySQL database using Python and the `mysql-connector-python` package.

The project connects to the `usersdb` database, creates a `laptop` table, inserts records, retrieves data, updates existing records, and deletes records.

## Requirements

- Python
- UV
- MySQL Server
- MySQL Connector for Python
- A MySQL database named `usersdb`

## Setup Instructions

### 1. Navigate to the project folder

```bash
cd ~/Documents/PerScholas/python-mysql-insert-data
```

### 2. Initialize the UV project

```bash
uv init
```

### 3. Install MySQL Connector

```bash
uv add mysql-connector-python
```

### 4. Create the database

Open MySQL and create the database if it does not already exist.

```sql
CREATE DATABASE usersdb;
```

### 5. Update your connection information

Modify each Python file with your MySQL credentials.

Example:

```python
conn = mydbconnection.connect(
    host="127.0.0.1",
    database="usersdb",
    user="new_user",
    password="YOUR_PASSWORD",
    port=3306,
    use_pure=True
)
```

### 6. Run the programs

Create the table:

```bash
uv run createtable.py
```

Insert a single record:

```bash
uv run insertsinglerecord.py
```

Insert multiple records:

```bash
uv run insertmultiplerecords.py
```

Read all records:

```bash
uv run fetchrecords.py
```

Update a record:

```bash
uv run updaterecord.py
```

Delete a record:

```bash
uv run deleterecord.py
```

## Expected Output

Example:

```text
Table is created
1 Record inserted successfully into Laptop table
Multiple records inserted successfully
Displaying all records...
Record updated successfully
Record deleted successfully
MySQL connection is closed
```

## Project Structure

```text
python-mysql-insert-data/
├── .venv/
├── createtable.py
├── insertsinglerecord.py
├── insertmultiplerecords.py
├── fetchrecords.py
├── updaterecord.py
├── deleterecord.py
├── pyproject.toml
├── uv.lock
├── README.md
└── screenshots/
```

## Concepts Practiced

- Connecting Python to MySQL
- Creating tables
- Executing SQL statements
- Inserting one record
- Inserting multiple records using `executemany()`
- Reading records using `SELECT`
- Updating records with `UPDATE`
- Deleting records with `DELETE`
- Using `commit()` to save changes
- Handling database exceptions with `try`, `except`, and `finally`
- Closing database connections properly

## Author

Roger Cruz