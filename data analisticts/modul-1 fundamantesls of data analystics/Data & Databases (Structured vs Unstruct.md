 Data & Databases (Structured vs Unstructured)TopicsData formats (CSV, XLSX, JSON, SQL, APIs)Databases RDBMS, Data WarehousesETL vs ELTOLTP vs OLAPD.md


1. Data & Databases

Data: Raw facts and information collected from different sources.

Database: An organized collection of data that can be stored, accessed, managed and updated.

Example: A college database stores student names, roll numbers, marks and attendance.


2. Structured vs Unstructured Data


Structured Data	/'Unstructured Data


Organized in rows and columns	/No fixed format

Easy to analyze/	More difficult to analyze

Example: Excel, SQL tables/	Example: Images, videos, emails


Remember: Structured = Organized data. Unstructured = Non-tabular data.

3. Data Formats


Format/	Full Form / Meaning	/Use

CSV	/Comma-Separated Values/	Stores tabular data in text format

XLSX/	Excel Spreadsheet/	Stores data in Excel sheets

JSON/	JavaScript Object Notation/	Stores data using keys and values

SQL/	Structured Query Language/	Queries and manages relational databases

API/	Application Programming Interface/	Allows different applications to exchange data


Examples:

- CSV: Name,Age,City
- XLSX: Excel file.
- JSON: {"name":"Rahul","age":25}
- SQL: SELECT * FROM Students;
- API: Fetching weather information from a weather service.


4. Databases: RDBMS & Data Warehouses


RDBMS (Relational Database Management System)

- Stores data in tables (rows and columns).
- Tables can be connected using keys.
- Used to manage structured data.
- Examples: MySQL, PostgreSQL, SQL Server, Oracle.

Data Warehouse

- Stores large amounts of historical data from multiple sources.
- Used for reporting and business analysis.
- Helps companies make decisions.
- Examples: Snowflake, Google BigQuery, Amazon Redshift.


Difference:
RDBMS/	Data Warehouse

Manages daily data/	Analyzes historical data

Supports transactions/	Supports analytics

Example: MySQL	/Example: Snowflake

5. ETL vs ELT

ETL = Extract, Transform, Load


1. Extract – Collect data from sources.
2. Transform – Clean and organize data.
3. Load – Store processed data in the destination.

ELT = Extract, Load, Transform

1. Extract – Collect data.
2. Load – Store raw data in the destination.
3. Transform – Clean and process data inside the destination.


  etl/elt


Transform before loading/	Transform after loading

Loads processed data	/Loads raw data first

Traditional data pipelines/	Modern cloud data pipelines


6. OLTP vs OLAP


OLTP (Online Transaction Processing)

- Handles daily business transactions.
- Focuses on fast data insertion and updating.
- Example: ATM withdrawals, online shopping orders, bank transactions.

OLAP (Online Analytical Processing)

- Analyzes large amounts of historical data.
- Helps with business decisions.
- Example: Monthly sales analysis, yearly profit reports.

OLTP	/OLAP

Daily transactions/	Data analysis
Current data	/Historical data
Fast updates	/Complex queries
Example: Banking/	Example: Sales reporting


