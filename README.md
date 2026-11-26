# E-Commerce Sales Analysis (SQL + Power BI)

## Overview
Analysis of an e-commerce business using a 5-table relational dataset: customers, products, orders, orderDetails, and regions. Built as a project for the TopMentor data analytics course.

## Tools
- SQL (MySQL) for querying and analysis
- Power BI for the data model, DAX measures, and dashboard

## Business questions answered
- Sales performance and trends
- Customer behaviour
- Product performance
- Temporal patterns (monthly/seasonal)
- Regional comparison
- Returns analysis

## Files
[Ecommerce_sql_Project.sql](https://github.com/user-attachments/files/35466119/Ecommerce_sql_Project.sql)
- [ SQL queries used]
- Ecommerce Project

1.General Sales Insights
1.1.	What is the total revenue generated over the entire period?
--->    
        SELECT SUM(O.Quantity*P.Price) AS Total_revenue
        FROM orderdetails O
        JOIN products P ON O.ProductID = P.ProductID;

1.2.	Revenue Excluding Returned Orders
--->    
       SELECT SUM(OD.Quantity*P.Price) AS revenue
       FROM orderdetails OD
       JOIN products P ON OD.ProductID = P.ProductID
       JOIN orders O ON OD.OrderID = O.OrderID
       WHERE O.IsReturned != TRUE;

1.3.	Total Revenue per Year / Month
--->   
        SELECT YEAR(O.OrderDate) AS YEAR, MONTH(O.OrderDate) AS MONTH, SUM(OD.Quantity*P.Price) AS revenue
        FROM orderdetails OD
        JOIN products P ON OD.ProductID = P.ProductID
        JOIN orders O ON OD.OrderID = O.OrderID
        WHERE O.IsReturned != TRUE
        GROUP BY YEAR(O.OrderDate),  MONTH(O.OrderDate)
        ORDER BY YEAR(O.OrderDate),  MONTH(O.OrderDate);

1.4.	Revenue by Product / Category
--->    
        SELECT P.ProductName, P.Category, SUM(OD.Quantity*P.Price) AS revenue
        FROM orderdetails OD
        JOIN products P ON OD.ProductID = P.ProductID
        GROUP BY  P.ProductName, P.Category
        ORDER BY revenue;

1.5.	What is the average order value (AOV) across all orders?
--->   
         SELECT SUM(OD.Quantity*P.Price) / COUNT(DISTINCT O.OrderID) AS AVG_ORDER_VALUE
         FROM orderdetails OD
         JOIN products P ON OD.ProductID = P.ProductID
         JOIN orders O ON OD.OrderID = O.OrderID;


1.6.	AOV per Year / Month
--->   
         SELECT YEAR(O.OrderDate) AS YEAR, MONTH(O.OrderDate) AS MONTH, SUM(OD.Quantity*P.Price) / COUNT(DISTINCT O.OrderID) AS
          AVG_ORDER_VALUE
         FROM orderdetails OD
         JOIN products P ON OD.ProductID = P.ProductID
         JOIN orders O ON OD.OrderID = O.OrderID
         GROUP BY YEAR(O.OrderDate),  MONTH(O.OrderDate)
         ORDER BY YEAR(O.OrderDate),  MONTH(O.OrderDate);

1.7.	What is the average order size by region?
--->    
       SELECT R.RegionName, R.Country, SUM(OD.Quantity*P.Price) / COUNT(DISTINCT O.OrderID) AS AVG_ORDER_VALUE
       FROM orderdetails OD
       JOIN products P ON OD.ProductID = P.ProductID
       JOIN orders O ON OD.OrderID = O.OrderID
       JOIN customers C ON O.CustomerID = C.CustomerID
       JOIN regions R ON C.RegionID = R.RegionID
       GROUP BY R.RegionName, R.Country
       ORDER BY R.RegionName, R.Country;


2.Customer Insights
2.1.	Who are the top 10 customers by total revenue spent?
--->   
       SELECT C.CustomerID, C.CustomerName, SUM(OD.Quantity*P.Price) AS TOTAL_REVENUE
       FROM orderdetails OD
       JOIN products P ON OD.ProductID = P.ProductID
       JOIN orders O ON OD.OrderID = O.OrderID
       JOIN customers C ON O.CustomerID = C.CustomerID
       GROUP BY C.CustomerID, C.CustomerName
       ORDER BY TOTAL_REVENUE DESC
       LIMIT 10;


2.2.	What is the repeat customer rate?
--->    
       SELECT CustomerID, COUNT(DISTINCT OrderID) AS ORDER_COUNT
       FROM orders
       GROUP BY CustomerID
       HAVING COUNT(DISTINCT OrderID) > 1
       ORDER BY ORDER_COUNT DESC;

2.3.	What is the average time between two consecutive orders for the same customer Region-wise?
--->   
        SELECT RegionID, AVG(days_between) AS avg_days_between_orders
        FROM (
               SELECT O.CustomerID, C.RegionID, O.OrderDate, DATEDIFF(O.OrderDate, LAG(O.OrderDate) OVER (PARTITION BY O.CustomerID ORDER
               BY O.OrderDate)) AS days_between
               FROM orders O
               JOIN customers C ON O.CustomerID = C.CustomerID
             ) AS AVG_DAYS
        WHERE days_between IS NOT NULL
        GROUP BY RegionID; 

2.4.	Customer Segment (based on total spend)
•	Platinum: Total Spend > 1500
•	Gold: 1000–1500
•	Silver: 500–999
•	Bronze: < 500
--->
        SELECT C.CustomerID, C.CustomerName, SUM(OD.Quantity*P.Price) AS Total_Spend,
        CASE
             WHEN SUM(OD.Quantity*P.Price) > 1500 THEN 'PLATINUM'
             WHEN SUM(OD.Quantity*P.Price) BETWEEN 1000 AND 1500 THEN 'GOLD'
             WHEN SUM(OD.Quantity*P.Price) BETWEEN 500 AND 999 THEN 'SILVER'
             ELSE 'BRONZE'
             END AS CUSTOMER_SEGMENT
        FROM customers C
        JOIN orders O ON C.CustomerID = O.CustomerID
        JOIN orderdetails OD ON O.OrderID = OD.OrderID
        JOIN products P ON OD.ProductID = P.ProductID
        WHERE O.IsReturned != TRUE
        GROUP BY C.CustomerID, C.CustomerName
        ORDER BY Total_Spend DESC; 

2.5.	What is the customer lifetime value (CLV)?
--->    
        SELECT AVG(CUSTOMER_TOTAL) AS AVG_CLV
        FROM (
              SELECT O.CustomerID, SUM(OD.Quantity*P.Price) AS CUSTOMER_TOTAL
              FROM orderdetails OD 
              JOIN products P ON OD.ProductID = P.ProductID
              JOIN orders O ON OD.OrderID = O.OrderID
              GROUP BY O.CustomerID
	    ) AS CUSTOMER_REVENUE; 


3.Product & Order Insights
3.1.	What are the top 10 most sold products (by quantity)?
--->   
        SELECT  P.ProductID, P.ProductName, SUM(OD.Quantity) AS TOTAL_QUANTITY_SOLD
        FROM orderdetails OD
        JOIN products P ON OD.ProductID = P.ProductID
        GROUP BY P.ProductID, P.ProductName
        ORDER BY TOTAL_QUANTITY_SOLD DESC
        LIMIT 10;

3.2.	What are the top 10 most sold products (by revenue)?
--->    
        SELECT P.ProductID, P.ProductName, SUM(OD.Quantity*P.Price) AS REVENUE
        FROM orderdetails OD
        JOIN products P ON OD.ProductID = P.ProductID
        GROUP BY P.ProductID, P.ProductName
        ORDER BY REVENUE DESC
        LIMIT 10;

3.3.	Which products have the highest return rate?
--->   
        SELECT P.ProductID, P.ProductName, SUM(CASE WHEN O.IsReturned = 1 THEN OD.Quantity ELSE 0 END) AS RETURNED_QTY, SUM(OD.Quantity) AS TOTAL_QTY, 
        ROUND(SUM(CASE WHEN O.IsReturned = 1 THEN OD.Quantity ELSE 0 END) * 100 / SUM(OD.Quantity), 2) AS RETURN_RATE
        FROM orderdetails OD 
        JOIN orders O ON OD.OrderID = O.OrderID
        JOIN products P ON OD.ProductID = P.ProductID
        GROUP BY P.ProductID, P.ProductName
        ORDER BY RETURN_RATE DESC
        LIMIT 10;
 
3.4.	Return Rate by Category
--->   
        SELECT P.Category, SUM(CASE WHEN O.IsReturned = 1 THEN OD.Quantity ELSE 0 END) AS RETURNED_QTY, SUM(OD.Quantity) AS TOTAL_QTY, 
        ROUND(SUM(CASE WHEN O.IsReturned = 1 THEN OD.Quantity ELSE 0 END) * 100 / SUM(OD.Quantity), 2) AS RETURN_RATE
        FROM orderdetails OD 
        JOIN orders O ON OD.OrderID = O.OrderID
        JOIN products P ON OD.ProductID = P.ProductID
        GROUP BY P.Category
        ORDER BY RETURN_RATE DESC;

3.5.	What is the average price of products per region?
--->   
       SELECT R.RegionName, R.Country, ROUND(AVG(P.Price), 2) AS AVG_PRICE
       FROM products P
       JOIN orderdetails OD ON P.ProductID = OD.ProductID
       JOIN orders O ON OD.OrderID = O.OrderID
       JOIN customers C ON O.CustomerID = C.CustomerID
       JOIN regions R ON C.RegionID = R.RegionID
       GROUP BY R.RegionName, R.Country
       ORDER BY AVG_PRICE DESC;

3.6.	What is the sales trend for each product category?
--->   
        SELECT P.Category, DATE_FORMAT(O.OrderDate, '%Y-%m') AS MONTH, SUM(OD.Quantity*P.Price) AS REVENUE, SUM(OD.Quantity) AS QUANTITY_SOLD
        FROM orderdetails OD
        JOIN orders O ON OD.OrderID = O.OrderID
        JOIN products P ON OD.ProductID = P.ProductID
        GROUP BY P.Category, DATE_FORMAT(O.OrderDate, '%Y-%m') 
        ORDER BY P.Category, MONTH;

4.Temporal Trends
4.1.	What are the monthly sales trends over the past year?
--->   
        SELECT MONTH, MONTHLY_REVENUE, LAG(MONTHLY_REVENUE) OVER (ORDER BY MONTH) AS PREV_MONTH_REVENUE,ROUND((MONTHLY_REVENUE - LAG(MONTHLY_REVENUE)  OVER (ORDER BY MONTH)) / 
         LAG(MONTHLY_REVENUE) OVER (ORDER BY MONTH) * 100, 2) AS GROWTH
        FROM (
               SELECT DATE_FORMAT(O.OrderDate, '%Y-%m') AS MONTH, SUM(OD.Quantity*P.Price) AS MONTHLY_REVENUE
               FROM orders O 
               JOIN orderdetails OD ON O.OrderID = OD.OrderID
               JOIN products P ON OD.ProductID = P.ProductID
               GROUP BY DATE_FORMAT(O.OrderDate, '%Y-%m')
	     )T
        ORDER BY MONTH;
  
4.2.	How does the average order value (AOV) change by month or week?
--->   
        SELECT DATE_FORMAT(O.OrderDate, '%Y-%m') AS MONTH, SUM(OD.Quantity*P.Price) AS MONTHLY_REVENUE, COUNT(DISTINCT O.OrderID) AS NUM_ORDERS, 
            ROUND(SUM(OD.Quantity*P.Price) / COUNT(DISTINCT O.OrderID), 2) AS AVG_ORDER_VALUE
        FROM orders O 
        JOIN orderdetails OD ON O.OrderID = OD.OrderID
        JOIN products P ON OD.ProductID = P.ProductID
        GROUP BY DATE_FORMAT(O.OrderDate, '%Y-%m')
        ORDER BY MONTH;

5.Regional Insights
5.1.	Which regions have the highest order volume and which have the lowest?
--->    
        SELECT *
        FROM (
	       SELECT R.RegionName, COUNT(DISTINCT O.OrderID) AS ORDER_VOLUME
               FROM orders O
               JOIN customers C ON O.CustomerID = C.CustomerID
               JOIN regions R ON C.RegionID = R.RegionID
               GROUP BY R.RegionName
               ORDER BY ORDER_VOLUME DESC
               LIMIT 1
	     )U
         UNION ALL
         SELECT *
         FROM (
	        SELECT R.RegionName, COUNT(DISTINCT O.OrderID) AS ORDER_VOLUME
                FROM orders O
                JOIN customers C ON O.CustomerID = C.CustomerID
                JOIN regions R ON C.RegionID = R.RegionID
                GROUP BY R.RegionName
                ORDER BY ORDER_VOLUME
	        LIMIT 1
	      )T;

5.2.	What is the revenue per region and how does it compare across different regions?
--->    
        SELECT R.RegionName, SUM(OD.Quantity*P.Price) AS TOTAL_REVENUE, ROUND(SUM(OD.Quantity*P.Price) * 100 / SUM(SUM(OD.Quantity*P.Price)) OVER (), 2) AS PERCENTAGE_OF_TOTAL,
         COUNT(DISTINCT O.OrderID) AS ORDER_COUNT,
        ROUND(SUM(OD.Quantity*P.Price) / COUNT(DISTINCT O.OrderID), 2) AS AVG_ORDER_VALUE
        FROM regions R 
        JOIN customers C ON R.RegionID = C.RegionID
        JOIN orders O ON C.CustomerID = O.CustomerID
        JOIN orderdetails OD ON O.OrderID = OD.OrderID
        JOIN products P ON OD.ProductID = P.ProductID
        GROUP BY R.RegionName
        ORDER BY TOTAL_REVENUE DESC;

6.Return & Refund Insights
6.1.	What is the overall return rate by product category?
--->    
        SELECT P.Category, COUNT(DISTINCT OD.OrderID) AS TOTAL_ORDERS, COUNT(DISTINCT CASE WHEN O.IsReturned = 1 THEN OD.OrderID END) AS RETURNED_ORDERS, 
         ROUND(COUNT(DISTINCT CASE WHEN O.IsReturned = 1 THEN OD.OrderID END) * 100 / COUNT(DISTINCT OD.OrderID), 2 ) AS RETURN_RATE_PERCENTAGE
        FROM orderdetails OD
        JOIN orders O ON OD.OrderID = O.OrderID
        JOIN products P ON OD.ProductID = P.ProductID
        GROUP BY P.Category
        ORDER BY RETURN_RATE_PERCENTAGE DESC;

6.2.	What is the overall return rate by region?
--->    
        SELECT R.RegionName, COUNT(O.OrderID) AS TOTAL_ORDERS, SUM(CASE WHEN O.IsReturned = 1 THEN 1 ELSE 0 END) AS RETURNED_ORDERS, 
         ROUND(SUM(CASE WHEN O.IsReturned = 1 THEN 1 ELSE 0 END) * 100 / COUNT(O.OrderID), 2 ) AS RETURN_RATE_PERCENTAGE
        FROM orders O
        JOIN customers C ON O.CustomerID = C.CustomerID
        JOIN regions R ON C.RegionID = R.RegionID
        GROUP BY R.RegionName
        ORDER BY RETURN_RATE_PERCENTAGE DESC;

6.3.	Which customers are making frequent returns?
--->    
        SELECT C.CustomerID, C.CustomerName, COUNT(O.OrderID) AS TOTAL_ORDERS, SUM(CASE WHEN O.IsReturned = 1 THEN 1 ELSE 0 END) AS RETURNED_ORDERS, 
         ROUND(SUM(CASE WHEN O.IsReturned = 1 THEN 1 ELSE 0 END) * 100 / COUNT(O.OrderID), 2 ) AS RETURN_RATE_PERCENTAGE
        FROM orders O
        JOIN customers C ON O.CustomerID = C.CustomerID
        GROUP BY C.CustomerID, C.CustomerName
        HAVING SUM(CASE WHEN O.IsReturned = 1 THEN 1 ELSE 0 END) >=3
        ORDER BY RETURN_RATE_PERCENTAGE DESC, RETURNED_ORDERS;

- [ecommerce_template.pptx](https://github.com/user-attachments/files/35466253/ecommerce_template.pptx)
- [ecommerce_template.pptx.pdf](https://github.com/user-attachments/files/35466578/ecommerce_template.pptx.pdf)

## Key insights
- Total revenue across the full period is 2.76M, reflecting all recorded order transactions regardless of return status.
- 96% of customers are repeat buyers, indicating extremely strong customer retention  and loyalty
- Platinum customers have an average CLV of 15K+, more than 10x that of Gold and Bronze segments combined, confirming they’re the primary revenue driver

## Author
Tejaswini | [www.linkedin.com/in/tejaswini-l-m-ds]
