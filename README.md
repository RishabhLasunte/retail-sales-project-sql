🛒 Retail Sales Analysis — SQL Project (PostgreSQL)
📌 Project Overview

This project is an end-to-end SQL analysis of a retail sales dataset using PostgreSQL.
The goal is to transform raw transactional data into meaningful business insights through structured querying.

The project demonstrates real-world data analyst skills including:

Data cleaning

Exploratory analysis

Business problem solving

Aggregations and reporting

Window functions

Customer behavior analysis

This project simulates how SQL is used in real companies to answer business questions.

🗂 Dataset Description

The dataset contains transactional retail sales data with the following fields:

Column	Description
transactions_id	Unique transaction identifier
sale_date	Date of purchase
sale_time	Time of purchase
customer_id	Unique customer identifier
gender	Customer gender
age	Customer age
category	Product category
quantity	Units purchased
price_per_unit	Price per item
cogs	Cost of goods sold
total_sale	Total transaction value
🧹 Data Cleaning Steps

Before analysis, the dataset was validated and cleaned:

Checked for NULL values across all columns

Identified incomplete records

Removed invalid transactions

Ensured consistent structure for analysis

This step ensures reliable analytical results.

🔍 Exploratory Data Analysis

Initial exploration answered key dataset questions:

Total number of sales transactions

Number of unique customers

Number of product categories

Category distribution

This helped understand the scale and structure of the data.

📊 Business Questions Solved

The project answers real business-focused questions:

Sales on a specific date

High-quantity clothing transactions in November

Total sales per category

Average customer age for beauty purchases

Transactions above a revenue threshold

Gender-based category transaction analysis

Best selling month per year

Top 5 highest spending customers

Unique customers per category

Sales performance by time-of-day shift

These questions simulate real retail performance analysis.

🧠 Key SQL Concepts Used

SELECT filtering

GROUP BY aggregations

HAVING clauses

Date extraction functions

CASE statements

CTEs (Common Table Expressions)

Window functions (RANK)

Subqueries

DISTINCT analysis

Data cleaning logic

📈 Key Insights

Sales performance varies significantly by category

A small group of customers drives high revenue

Monthly trends highlight peak sales periods

Purchase behavior differs across time-of-day shifts

Customer demographics influence buying patterns

🛠 Tools & Technologies

PostgreSQL

SQL

Relational database design

Analytical querying

🚀 How to Run This Project

Create a PostgreSQL database

Run the table creation script

Import dataset

Execute analysis queries

All SQL scripts are included in this repository.

🎯 Skills Demonstrated

✔ Data cleaning in SQL
✔ Business-focused querying
✔ Analytical thinking
✔ Customer segmentation
✔ Performance analysis
✔ SQL problem solving
