📚 Library Management System (SQL Project)
📌 Project Overview

The Library Management System is a SQL-based project designed to efficiently manage library operations such as books, members, borrowing records, and fines.

It automates manual processes, improves data accuracy, and enables powerful insights using SQL queries and database design.

🎯 Objective
To design a structured relational database for a library
To manage books, members, categories, and loans efficiently
To perform advanced SQL queries for insights and reporting
To demonstrate real-world database management using SQL
🏗️ Database Design
📊 Entities Used:
Authors
Books
Categories
Members
Loans
🔗 Relationships:
Books are linked to Authors and Categories
Members borrow Books through Loans
Loans track issue date, return date, and fines
🧱 Tables Description
📘 Books Table
Stores book details like title, author, category, and availability
👤 Members Table
Contains member information and registration details
🗂️ Categories Table
Classifies books into different genres
🔁 Loans Table
Tracks borrowing, return dates, and overdue status
✍️ Authors Table
Maintains author-related information
🔍 SQL Concepts Used
🔗 Joins
INNER JOIN
LEFT JOIN
RIGHT JOIN
FULL OUTER JOIN (using UNION)
📊 Aggregations
COUNT()
SUM()
GROUP BY
HAVING
🪟 Window Functions
RANK()
Running Total using SUM() OVER()
🧠 Advanced SQL
Common Table Expressions (CTE)
Subqueries
Conditional Logic (CASE)
Date Functions
📈 Key Features & Insights
📌 Identify most borrowed books
📌 Track active and inactive members
📌 Detect overdue books and fines
📌 Analyze category-wise popularity
📌 Monitor borrowing trends over time
🧪 Sample Queries Included
Get book details with author and category
List members with their latest loan
Find top 10 most borrowed books
Identify members with more than 2 loans
Rank books based on borrow frequency
Calculate cumulative loan activity
Detect overdue books using date logic
