# DATA DIGGER – SQL Database Project

## 📌 Project Overview
Data Digger is a simple SQL database project that demonstrates how to create and manage a database using SQL commands. It contains four tables: Customers, Orders, Products, and OrderDetails.

The project demonstrates basic database operations such as creating tables, inserting records, updating records, deleting records, and retrieving data using SQL queries.

## 🎯 Objectives
- To understand SQL database creation.
- To learn how to create tables and define primary keys.
- To understand foreign key relationships.
- To insert, update, and delete records.
- To retrieve and filter data using SQL queries.
- To perform aggregate operations on data.

## 🗂️ Database Tables

### 1. Customers
Stores customer information:
- Customer_ID
- Name
- Email
- Address

### 2. Orders
Stores customer order information:
- Order_id
- Customer_id
- Order_date
- Total_amount

### 3. Products
Stores product information:
- Product_id
- Product_Name
- Price
- Stock

### 4. OrderDetails
Stores details about products included in orders:
- OrderDetail_ID
- Order_id
- Product_id
- Quantity
- Sub_Total

## ⚙️ SQL Operations Used

1. **CREATE TABLE** – Creates database tables.
2. **INSERT INTO** – Adds records to tables.
3. **SELECT** – Displays records.
4. **UPDATE** – Modifies existing records.
5. **DELETE** – Removes records.
6. **WHERE** – Filters records based on conditions.
7. **ORDER BY** – Sorts records.
8. **GROUP BY** – Groups records.
9. **Aggregate Functions** – Uses MAX(), MIN(), AVG(), SUM(), and COUNT().
10. **BETWEEN** – Filters values within a specified range.
11. **LIMIT** – Limits the number of returned records.

## 🔗 Table Relationships

- Customers → Orders: One customer can have multiple orders.
- Orders → OrderDetails: One order can contain multiple product details.
- Products → OrderDetails: One product can appear in multiple order details.

## 💻 Technologies Used
- SQL
- MySQL
- XAMPP / phpMyAdmin

## ▶️ How to Run the Project

1. Install and open XAMPP.
2. Start MySQL.
3. Open `http://localhost/phpmyadmin`.
4. Create a new database named `data_digger`.
5. Select the database.
6. Open the SQL tab.
7. Copy and execute the SQL commands in the correct order:
   - Customers
   - Orders
   - Products
   - OrderDetails
8. Run the SELECT queries to view the results.

## 📚 Conclusion
The Data Digger project helps beginners understand SQL concepts and database management. It provides practical knowledge of table creation, relationships, data manipulation, filtering, sorting, and aggregate functions.

**Project Name:** Data Digger  
**Language:** SQL  
**Database:** MySQL
https://drive.google.com/drive/folders/1rakLfFwgp6ZoGRfLXz_JQaV-NyMR2WX0?usp=sharing
