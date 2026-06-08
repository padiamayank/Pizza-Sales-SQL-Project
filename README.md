# Pizza Sales Analysis SQL Project

## Project Overview

**Project Title**: Retail Sales Analysis  
**Level**: Beginner  
**Database**: `pizzasales`

This project is designed to demonstrate SQL skills and techniques typically used by data analysts to explore, clean, and analyze retail sales data. The project involves setting up a retail sales database, performing exploratory data analysis (EDA), and answering specific business questions through SQL queries. This project is ideal for those who are starting their journey in data analysis and want to build a solid foundation in SQL.

## Objectives

1. **Set up a pizza sales database**: Create and populate a pizza sales database with the provided sales data.
2. **Data Cleaning**: Identify and remove any records with missing or null values.
3. **Exploratory Data Analysis (EDA)**: Perform basic exploratory data analysis to understand the dataset.
4. **Business Analysis**: Use SQL to answer specific business questions and derive insights from the sales data.

## Project Structure

### 1. Database Setup

- **Database Creation**: The project starts by creating a database named `pizzasales`.
- The project uses four tables:

- Orders
- Order Details
- Pizzas
- Pizza Types

### Database Relationship

Orders → Order_Details → Pizzas → Pizza_Types


```sql

CREATE DATABASE pizzasales;

CREATE TABLE orders (
	order_id INT PRIMARY KEY,
	order_date DATE,
	order_time TIME
);

SELECT * FROM orders;

CREATE TABLE order_details (
	order_details_id INT PRIMARY KEY,
	order_id INT,
	pizza_id VARCHAR(50),
	qunatity INT
);

ALTER TABLE order_details
RENAME COLUMN qunatity TO quantity;

CREATE TABLE pizzas (
	pizza_id VARCHAR(50),
	pizza_type_id VARCHAR(50),
	size VARCHAR(50),
	price NUMERIC(10,2)
)

CREATE TABLE pizza_types (
	pizza_type_id VARCHAR(50),
	name VARCHAR(50) NOT NULL,
	category VARCHAR(50) NOT NULL,
	ingredients VARCHAR(100)
);

```

### 2. Data Exploration & Cleaning

- Count records in each table.
- Explore pizza categories and sizes.
- Verify relationships between tables.
- Analyze data consistency.

### 3. Data Analysis & Findings

The following SQL queries were developed to answer specific business questions:

1. **Retrieve the total number of orders placed.**:
```sql

SELECT COUNT(order_id) AS orders_placed
FROM orders;

```

2. **Calculate the total revenue generated from pizza sales.**:
```sql

SELECT ROUND(SUM(od.quantity * p.price),2) AS total_revenue
FROM order_details od
JOIN
pizzas p
ON od.pizza_id = p.pizza_id;

```

3. **Identify the highest-priced pizza.**:
```sql

SELECT pt.name, p.price
FROM pizza_types pt
JOIN
pizzas p
ON pt.pizza_type_id = p.pizza_type_id
ORDER BY price DESC
LIMIT 1;

```

4. **Identify the most common pizza size ordered.**:
```sql

SELECT p.size, COUNT(od.order_details_id) AS count
FROM pizzas p
JOIN order_details od
ON od.pizza_id = p.pizza_id
GROUP BY size
ORDER BY size
LIMIT 1;

```

5. **List the top 5 most ordered pizza types along with their quantities.**:
```sql
SELECT pt.name, SUM(od.quantity) AS quantity
FROM pizza_types pt
JOIN
pizzas p
ON pt.pizza_type_id = p.pizza_type_id
JOIN 
order_details od
ON od.pizza_id = p.pizza_id
GROUP BY pt.name
ORDER BY quantity DESC
LIMIT 5;
```

6. **Join the necessary tables to find the total quantity of each pizza category ordered.**:
```sql
SELECT pt.category, SUM(od.quantity) AS quantity
FROM pizza_types pt
JOIN
pizzas p
ON pt.pizza_type_id = p.pizza_type_id
JOIN 
order_details od
ON od.pizza_id = p.pizza_id
GROUP BY category
ORDER BY quantity DESC;
```

7. **Determine the distribution of orders by hour of the day.**:
```sql
SELECT EXTRACT(HOUR FROM order_time) AS hour, COUNT(order_id) AS order_count
FROM orders
GROUP BY hour
ORDER BY hour;
```

8. **Join relevant tables to find the category-wise distribution of pizzas.**:
```sql
SELECT category, COUNT(name) FROM pizza_types
GROUP BY category;
```

9. **Group the orders by date and calculate the average number of pizzas ordered per day.**:
```sql
SELECT ROUND(AVG(quantity),0) FROM
(SELECT o.order_date, SUM(od.quantity) AS quantity
FROM orders o
JOIN 
order_details od
ON o.order_id = od.order_id
GROUP BY o.order_date) AS order_quantity;
```

10. **Determine the top 3 most ordered pizza types based on revenue.**:
```sql
SELECT pt.name, SUM(od.quantity * p.price) AS total_revenue
FROM pizza_types pt
JOIN
pizzas p
ON p.pizza_type_id = pt.pizza_type_id
JOIN 
order_details od
ON od.pizza_id = p.pizza_id
GROUP BY pt.name
ORDER BY total_revenue DESC
LIMIT 3;
```

11. **Calculate the percentage contribution of each pizza type to total revenue.**:
```sql
SELECT pt.category, ROUND(SUM(od.quantity * p.price) * 100.0 / (SELECT SUM(od.quantity * p.price)
FROM order_details od
JOIN pizzas p
ON od.pizza_id = p.pizza_id),2) AS revenue_percentage
FROM pizza_types pt
JOIN
pizzas p
ON pt.pizza_type_id = p.pizza_type_id
JOIN 
order_details od
ON od.pizza_id = p.pizza_id
GROUP BY pt.category
ORDER BY revenue_percentage DESC;
```

12. **Analyze the cumulative revenue generated over time.**:
```sql
SELECT order_date, SUM(revenue) OVER(ORDER BY order_date) AS cumulative_revenue
FROM
(SELECT o.order_date, SUM(od.quantity * p.price) AS revenue
FROM order_details od
JOIN 
pizzas p
ON od.pizza_id = p.pizza_id
JOIN
orders o
ON o.order_id = od.order_id
GROUP BY o.order_date
ORDER BY o.order_date) AS sales;
```

13. **Determine the top 3 most ordered pizza types based on revenue for each pizza category.**:
```sql
SELECT pt.name, SUM(od.quantity * p.price) AS revenue
FROM pizza_types pt
JOIN
pizzas p
ON pt.pizza_type_id = p.pizza_type_id
JOIN order_details od
ON p.pizza_id = od.pizza_id
GROUP BY pt.name, pt.category
ORDER BY revenue DESC
LIMIT 3;
```

## Findings

### Revenue Insights

- Top-performing pizzas contribute significantly to total revenue.
- Premium pizzas generate higher revenue per order.
- Revenue is concentrated among a few pizza categories.

### Customer Ordering Behavior

- Peak order activity occurs during lunch and dinner hours.
- Medium and Large pizzas are the most popular sizes.
- Daily sales remain relatively stable throughout the year.

### Product Performance

- Certain pizza categories consistently outperform others.
- Top-selling pizzas account for a large share of total orders.
- Category-level analysis highlights customer preferences.

## Reports

- Total Orders
- Total Revenue
- Revenue Trends
- Average Daily Orders

### Product Performance Report

- Top Selling Pizzas
- Revenue by Pizza Type
- Revenue by Category

### Customer Behavior Report

- Peak Ordering Hours
- Popular Pizza Sizes
- Daily Ordering Trends

## SQL Concepts Used

- SELECT Statements
- Aggregate Functions (COUNT, SUM, AVG, ROUND)
- INNER JOIN
- GROUP BY
- ORDER BY
- LIMIT
- Subqueries
- CTEs
- Window Functions
- Date & Time Functions

## Conclusion

This project demonstrates how SQL can be used to transform raw transactional data into meaningful business insights. Through sales analysis, customer behavior analysis, and revenue tracking, the project showcases practical SQL skills used in real-world business scenarios.

## How to Use

1. **Clone the Repository**: Clone this project repository from GitHub.
2. **Set Up the Database**: Run the SQL scripts provided in the `Pizza Sales Project.sql` file to create and populate the database.
3. **Run the Queries**: Use the SQL queries provided in the `Pizza Sales Project.sql` file to perform your analysis.
4. **Explore and Modify**: Feel free to modify the queries to explore different aspects of the dataset or answer additional business questions.

## Author - Mayank Padia

This project is part of my portfolio, showcasing the SQL skills essential for data analyst roles. If you have any questions, feedback, or would like to collaborate, feel free to get in touch!

### Stay Updated and Join the Community

Thank you for your support, and I look forward to connecting with you!
