# SQL Database Connection and Data Inspection Using Python

## Project Overview

This project demonstrates how to connect a SQL database to Python using a Jupyter Notebook, organize the database tables into a single Python dictionary, and perform initial data inspection.

The goal is to make it easier to explore multiple SQL tables in Python and understand their structure and contents before further analysis.

## Project Objectives

- Establish a connection between a SQL database and Python in Jupyter Notebook.
- Access the tables available in the database.
- Load the tables into Python for exploration.
- Store the tables in a dictionary, using table names as keys and their corresponding data as values.
- Conduct initial data inspection to understand the datasets.

## Workflow

### 1. Connect SQL to Python

Establish a database connection from a Jupyter Notebook using the credentials, connector, and connection settings required by the SQL database.

### 2. Load Database Tables

Retrieve the database tables and load their data into Python.

### 3. Organize Tables in a Dictionary

Store the loaded tables in one dictionary so they can be accessed by table name.

Conceptual structure:

```python
# Illustration of the dictionary structure, not the notebook's exact code
{
    "table_name_1": dataframe_1,
    "table_name_2": dataframe_2,
}
```

### 4. Perform Data Inspection

Explore the tables to understand their structure and contents. Common inspection activities include:

- Previewing the first few rows of each table.
- Checking the number of rows and columns.
- Examining column names and data types.
- Identifying missing values.
- Reviewing basic descriptive statistics where relevant.

> **Note:** Edit this list to match the checks actually included in your notebook.

## Tools and Technologies

- **Python** for database access and inspection.
- **Jupyter Notebook** for running and documenting the analysis.
- **SQL database** as the data source.
- **Python dictionary** for organizing loaded tables.

Add the specific database platform and Python libraries used in your notebook (for example, your SQL connector and pandas) if applicable.

## How to Use

1. Clone or download this repository.
2. Install the Python packages imported by the notebook.
3. Configure the database connection for your own SQL environment.
4. Open the notebook in Jupyter Notebook or JupyterLab.
5. Run the cells in order to connect, load tables, and inspect the data.

**Security:** Do not commit database passwords, connection strings containing secrets, or private data to GitHub. Use environment variables or another secure configuration method for credentials.

## Outcome

The notebook brings SQL tables into a single, accessible Python dictionary and provides an initial overview of their contents and structure. This creates a useful starting point for data cleaning, exploratory data analysis, and additional SQL/Python analysis.

## Repository Contents

- **Jupyter Notebook (`.ipynb`)**: Contains the code for the database connection, table loading, dictionary creation, and data inspection.
- **README.md**: Explains the project's purpose, workflow, and usage.
