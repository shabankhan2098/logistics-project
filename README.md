# 🚚 Logistics Data Cleaning & Transformation Project

## 📌 About the Project

This is an end-to-end data cleaning and transformation project based on the logistics industry.

The project uses raw logistics data that contains different types of data quality issues, such as duplicate records, missing values, incorrect formats, inconsistent names and invalid data.

The main goal is to clean, organize and transform this raw data into a reliable format that can be used for further analysis and reporting.

I built this project using Python, Pandas and PostgreSQL while following the **Medallion Architecture**.

## 🎯 Project Objectives

- Work with real-world-style messy logistics data.
- Identify and handle duplicate records.
- Find and fix missing and incorrect values.
- Standardize dates, phone numbers, city names and other columns.
- Maintain data consistency across multiple tables.
- Store cleaned data in PostgreSQL.
- Prepare structured data for future analysis and visualization.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Data processing and cleaning |
| Pandas | Data manipulation and transformation |
| PostgreSQL | Storing and managing data |
| SQLAlchemy | Connecting Python with PostgreSQL |
| Jupyter Notebook | Writing and executing Python code |
| Git & GitHub | Version control and project management |

## 🏗️ Project Architecture

This project follows the Medallion Architecture, which organizes data into different layers.

### 1. Bronze Layer - Raw Data

- Stores the original logistics datasets.
- Loads CSV files into PostgreSQL.
- Keeps the raw data before applying cleaning operations.

### 2. Silver Layer - Cleaned Data

- Removes duplicate records.
- Handles missing and invalid values.
- Standardizes inconsistent text and city names.
- Corrects date and phone number formats.
- Validates IDs and other important columns.
- Creates unique indexes to maintain ID uniqueness.

### 3. Gold Layer - Future Scope

The Gold Layer can be used to create business-ready tables for reporting and analysis.

## 📂 Project Structure

```text
logistics-project/
│
├── messy_logistics_data/
│   ├── customers.csv
│   ├── delivery_events.csv
│   ├── drivers.csv
│   ├── routes.csv
│   ├── shipments.csv
│   ├── vehicles.csv
│   └── warehouses.csv
│
├── setup.ipynb
├── bronze.ipynb
├── silver.ipynb
│
└── README.md
```

## 📊 Dataset Description

The project contains seven logistics datasets:

| Dataset | Description |
|---|---|
| Customers | Customer information |
| Delivery Events | Shipment delivery status and event details |
| Drivers | Driver information and contact details |
| Routes | Delivery route information |
| Shipments | Shipment and delivery details |
| Vehicles | Vehicle information and capacity |
| Warehouses | Warehouse information and locations |

## 🔄 Project Workflow

1. Generate and collect messy logistics datasets.
2. Load the datasets using Python and Pandas.
3. Connect Python to PostgreSQL using SQLAlchemy.
4. Store raw data in the Bronze layer.
5. Perform data cleaning and transformation.
6. Validate the cleaned data.
7. Store the cleaned data in the Silver layer.
8. Prepare the data for further analysis.

## 📚 What I Learned

Through this project, I improved my understanding of:

- Working with multiple datasets using Pandas.
- Identifying and fixing real-world data quality issues.
- Data cleaning and standardization.
- Handling missing values and duplicates.
- Connecting Python with PostgreSQL.
- Writing reusable data transformation code.
- Understanding the Medallion Architecture.
- Managing data using SQL and PostgreSQL.

## 🚀 Future Improvements

- Build the Gold layer.
- Perform SQL-based data analysis.
- Connect PostgreSQL to Power BI.
- Create interactive dashboards.
- Generate business insights from logistics data.

## 👨‍💻 Author

**Shaban Khan**

Aspiring Data Analyst | Python | SQL | PostgreSQL | Power BI

[GitHub Profile](https://github.com/shabankhan2098)

---

⭐ If you find this project useful, feel free to explore the repository and share your feedback!