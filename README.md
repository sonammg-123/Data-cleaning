## Importing the CSV into MySQL Workbench (Table Data Import Wizard)

I imported the dataset using **MySQL Workbench → Table Data Import Wizard**.

### Steps
1. Download the CSV file from this repository (example: `Call Center.csv`).
2. Open **MySQL Workbench** and connect to your MySQL server.
3. Create/select a schema (database). Example:
   ```sql
   CREATE DATABASE call_center_db;
   USE call_center_db;
   In the left panel, go to Navigator → SCHEMAS.
4.Right-click your schema (or right-click Tables) → Table Data Import Wizard.
5.Select the CSV file → click Next.
6.Choose Create new table and enter a table name (example: call_center).
7.Confirm import settings:
8.Field separator: ,
9.Text delimiter: "
10.Enable First row contains column names (if the CSV has headers)
11.Click Next → Import to finish.
