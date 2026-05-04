BI 3
EXACT STEP-BY-STEP PROCESS
STEP 1 — Extract the data
Import from Excel / OData
Open Power BI Desktop
Click Home → Get Data
Choose Excel Workbook or OData Feed
Select the file / paste URL
In Navigator select:
Products
Orders
Click Transform Data
This opens Power Query Editor
This completes Extraction

STEP 2 — Keep only required columns
Now in Products table
Press Ctrl + click and select:
ProductID
ProductName
QuantityPerUnit
UnitsInStock
Then:
Home → Remove Columns → Remove Other Columns
This keeps only useful columns.
This is Transformation Step 1

STEP 3 — Change datatype
Click UnitsInStock
Then:
Home → Data Type → Whole Number
If already whole number, leave it.
This ensures consistency.

STEP 4 — Expand Order_Details
Now select Orders table
Find column:
Order_Details
Click the expand icon (small double arrow)
Select only:
ProductID
UnitPrice
Quantity
Click OK
This merges related data into Orders table.
This is a very important ETL step.

STEP 5 — Create calculated column
Now create total sales for each order.
Go to:
Add Column → Custom Column
Column name:
LineTotal
Formula:
[Order_Details.UnitPrice] * [Order_Details.Quantity]
Click OK
This creates a derived field.
This is exactly what ETL transformation means.

STEP 6 — Rename columns
Rename these columns:
Order_Details.ProductID → ProductID
Order_Details.UnitPrice → UnitPrice
Order_Details.Quantity → Quantity
This improves readability.

STEP 7 — Load the data
Click:
Home → Close & Apply
This loads transformed data into Power BI.
This completes Loading

STEP 8 — Check relationship
Go to Model View (relationship icon left side)
Check whether:
Products.ProductID → Orders.ProductID
relationship is created.
If not:
Home → Manage Relationships → New
Connect:
Products.ProductID
Orders.ProductID
