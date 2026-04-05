Home Sales Performance Dashboard 📊
1. Business Problem
This project aims to provide actionable insights into the sales performance of an home sales business. Stakeholders need to monitor overall sales health, understand customer purchasing behaviors, and evaluate the efficiency of order fulfillment.

Key Business Questions Answered:

What are the overall Total Revenue, Total Orders, and Order Completion Rate?

Which product categories are driving the most revenue?

How are orders distributed across different shipping methods and order statuses?

What is the daily and monthly trend for revenue and customer acquisition?

2. Data Model (Star Schema)
To ensure optimal query performance and accurate data filtering, Star Schema data model is chosen for this project. This aligns with data warehousing best practices.

Fact Table: orders (captures transaction-level data such as cost, quantity, and order date).

Dimension Tables: customer, product, shipping, and payment (provide descriptive context for filtering and grouping).

![Image](https://github.com/user-attachments/assets/b5227c69-605b-4f4b-aa26-f7d72ed263ac)

3. DAX Highlights
To calculate dynamic business metrics, I created a dedicated *Measure table to keep the model organized. Below are some of the key DAX measures used to generate the KPIs:

Order Completion Rate:
Calculates the percentage of successfully completed orders out of the total orders placed.


M_Completion Rate = 
VAR _Total = COUNT(orders[order id])
VAR _Completed = CALCULATE(COUNTROWS(orders), orders[status] = "Completed")
RETURN DIVIDE(_Completed,_Total,0)


Total Revenue:
Aggregates the total sales cost across all transactions.

M_revenue = SUMX(orders,orders[quantity] * RELATED('product'[unit price]))

4. Dashboard & Key Insights
The interactive dashboard provides a comprehensive view of business operations, utilizing DAX measures and various visualization types (Waterfall chart, Donut chart, Bar charts, Matrix).

![Image](https://github.com/user-attachments/assets/c5776cad-28ec-4562-a0f8-2574516a8390)

Key Findings:

Revenue Drivers: The waterfall chart indicates that Office Chair and Office Desk are the primary contributors to the total revenue of 24.7M.

Fulfillment: The overall completion rate stands at 67%, indicating a potential area for operational improvement to reduce the 32.95% cancellation rate.

Shipping Preferences: Customers show a relatively balanced preference across Standard, Express, and Overnight shipping methods, suggesting a diverse need for delivery speeds.