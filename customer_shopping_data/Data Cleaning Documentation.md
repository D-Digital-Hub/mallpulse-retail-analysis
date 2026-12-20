### **Data Cleaning Documentation**

###### 1\. Convert invoice\_date to proper date format

&#x09;Why: Excel treats dates as serial numbers for calculations, and SQL requires a specific standard (ISO 8601). Converting to YYYY-MM-DD ensures the database recognizes the data as a timeline rather than a plain text string.

###### 2\. Remove leading and trailing spaces from text fields

&#x09;Why: Hidden spaces (e.g., " Lagos") cause errors during SQL queries. Removing them ensures that "Lagos" always matches "Lagos" when filtering or joining tables.

###### 3\. Standardize column names to lowercase with underscores

&#x09;Why: SQL syntax can be sensitive to spaces and capital letters. Using snake\_case (e.g., invoice\_date) prevents syntax errors and makes the code easier to write and read.

###### 4\. Remove duplicate rows

&#x09;Why: Duplicates skew analysis results (like overcounting revenue) and can cause "Primary Key" violations when importing data into a database.

###### 5\. Add total\_amount (quantity × unit\_price)

&#x09;Why: Calculating this at the source ensures data integrity. Rounding to 2 decimal places standardizes the currency format, making it ready for financial reporting in SQL.

###### 6\. Investigate missing, zero, or negative values

&#x09;Why: To ensure the dataset is "complete" and "logical." Since no blanks or negatives were found, the data is verified as high-quality and safe for mathematical aggregation (SUM, AVG) in the database.



