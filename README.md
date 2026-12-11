# Chinook SQL Analysis: Digital Music Store Business Insights

## 1. Project Overview

This project focuses on analyzing a digital music store database using SQL and Python.

The Chinook database is a sample SQLite database representing a digital music store. It contains information about artists, albums, tracks, customers, employees, invoices, and sales transactions.

The objective is to extract meaningful business insights by writing SQL queries directly from Python and transforming query results into Pandas DataFrames for further analysis and visualization.

## 2. Business Objectives

The main objectives are:

- Identify the best-selling music tracks.
- Determine which countries generate the highest revenue.
- Evaluate sales employee performance.
- Analyze monthly revenue trends.
- Identify the most profitable music genres.
- Translate structured sales data into actionable business insights.

## 3. Business Questions

This project addresses the following business questions:

1. Which are the 10 best-selling tracks?
2. Which country generates the most revenue?
3. Who is the top-performing sales employee?
4. How does monthly revenue change over time?
5. Which music genres generate the most revenue?

## 4. Dataset Description

**Dataset:** Chinook SQLite Database

**Source:** https://github.com/lerocha/chinook-database

The database contains 11 main tables:

| Table | Description |
|---|---|
| Album | Album information |
| Artist | Artist information |
| Customer | Customer information |
| Employee | Employee information |
| Genre | Music genre categories |
| Invoice | Sales transaction records |
| InvoiceLine | Individual transaction items |
| MediaType | Media format information |
| Playlist | Playlist information |
| PlaylistTrack | Playlist and track relationships |
| Track | Music and media track information |

## 5. Tools and Technologies

- Python
- SQLite
- sqlite3
- SQL
- Pandas
- Matplotlib
- Jupyter Notebook

## 6. Database Exploration

The database was connected using Python's built-in `sqlite3` library.

Database exploration included:

- Listing all database tables.
- Inspecting table columns and data types.
- Identifying primary keys.
- Identifying foreign key relationships.
- Exploring relationships between employees, customers, invoices, and tracks.

A total of 11 database tables and 11 foreign key relationships were identified.

## 7. SQL Analysis Methodology

The project uses the following SQL techniques:

- SELECT
- JOIN
- GROUP BY
- ORDER BY
- SUM()
- COUNT()
- AVG()
- DISTINCT
- LIMIT

Query results were loaded into Pandas DataFrames for further processing.

## 8. Business Analysis and Visualizations

### 8.1 Top 10 Best-Selling Tracks

Objective: Identify the 10 tracks with the highest sales volume.

SQL methodology:
- Join InvoiceLine, Track, Album, and Artist.
- Calculate total units sold.
- Calculate total revenue.
- Group results by track.
- Sort by sales volume and revenue.

![Top 10 Best-Selling Tracks](visualizations/top_10_tracks.png)

### 8.2 Revenue by Country

Objective: Identify the countries generating the highest revenue.

SQL methodology:
- Group invoice transactions by billing country.
- Calculate total revenue.
- Calculate transaction count.
- Calculate average transaction value.

![Revenue by Country](visualizations/revenue_by_country.png)

### 8.3 Sales Employee Performance

Objective: Evaluate sales employee performance.

Performance metrics:
- Total customers handled.
- Total transactions.
- Total revenue.
- Average transaction value.

![Employee Performance](visualizations/employee_performance.png)

### 8.4 Monthly Revenue Trend

Objective: Understand monthly revenue patterns and changes over time.

![Monthly Revenue](visualizations/monthly_revenue.png)

### 8.5 Revenue by Music Genre

Objective: Identify music genres generating the highest revenue.

![Genre Revenue](visualizations/genre_revenue.png)

## 9. Project Structure

```text
Chinook-SQL-Analysis/
│
├── data/
│   └── Chinook_Sqlite.sqlite
│
├── notebooks/
│   └── chinook_analysis.ipynb
│
├── results/
│   ├── employee_performance.csv
│   ├── genre_revenue.csv
│   ├── monthly_revenue.csv
│   ├── revenue_by_country.csv
│   └── top_10_tracks.csv
│
├── visualizations/
│   ├── employee_performance.png
│   ├── genre_revenue.png
│   ├── monthly_revenue.png
│   ├── revenue_by_country.png
│   └── top_10_tracks.png
│
├── README.md
├── requirements.txt
└── .gitignore
```

## 10. How to Run the Project

### Step 1: Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Navigate to the project directory

```bash
cd Chinook-SQL-Analysis
```

### Step 3: Create a virtual environment

```bash
python -m venv .venv
```

### Step 4: Activate the environment

Windows:

```bash
.venv\Scripts\activate
```

### Step 5: Install dependencies

```bash
pip install -r requirements.txt
```

### Step 6: Launch Jupyter Notebook

```bash
jupyter notebook
```

Open:

`notebooks/chinook_analysis.ipynb`

Run the notebook cells sequentially.

## 11. Key Business Insights

The analysis investigates five business dimensions:

- Product sales performance.
- Geographic revenue distribution.
- Sales employee performance.
- Monthly revenue trends.
- Genre revenue contribution.

Specific numerical findings and business recommendations should be reported based on the executed query results.

## 12. Conclusion

This project demonstrates how SQL and Python can be integrated to analyze structured business data.

By using SQLite for querying, Pandas for data manipulation, and Matplotlib for visualization, the project transforms raw transactional data into meaningful business information.

The workflow demonstrates practical skills in database exploration, relational data analysis, SQL aggregation, business performance measurement, and data visualization.

## 13. Author

**Data Analyst Portfolio Project**

Technologies: Python | SQL | SQLite | Pandas | Matplotlib

Dataset: Chinook Digital Music Store Database

https://roadmap.sh/projects/querying-sql-python