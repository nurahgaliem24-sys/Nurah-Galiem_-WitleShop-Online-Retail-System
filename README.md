# Nurah-Galiem-WitleShop-Online-Retail-System
WitleShop Online Retail System Data
WitleShop Online Retail System
Entity Relationship Diagram (ERD) Assignment
Introduction
WitleShop (Pty) Ltd is a South African online retail company that sells electronics, clothing and home appliances through a web and mobile platform. The company requires a database system to manage customers, products, orders, payments, deliveries and suppliers.
The purpose of this assignment is to identify the entities required for the WitleShop database, identify the primary and foreign keys, establish the relationships between entities, determine the cardinality of each relationship, and design a complete Entity Relationship Diagram (ERD).
________________________________________
**1. Identify All Entities**

Based on the business requirements, the following entities are required:
1.	Customer 
2.	Address 
3.	Product 
4.	Category 
5.	Supplier 
6.	Order 
7.	OrderItem 
8.	Payment 
9.	Delivery


**Explanation of the entities**

| Entity        | Description                                                        |
| ------------- | ------------------------------------------------------------------ |
| **Customer**  | Stores information about customers who register with WitleShop.    |
| **Address**   | Stores the delivery addresses registered by customers.             |
| **Product**   | Stores information about products sold by WitleShop.               |
| **Category**  | Stores product categories.                                         |
| **Supplier**  | Stores information about suppliers providing products.             |
| **Order**     | Stores information about orders placed by customers.               |
| **OrderItem** | Links products to orders and resolves the M:N relationship.        |
| **Payment**   | Stores payment information for an order.                           |
| **Delivery**  | Stores delivery information for an order and its delivery address. |

________________________________________
**2. Identify Primary Keys**
   
| Entity    | Primary Key     | Description                                    |
| --------- | --------------- | ---------------------------------------------- |
| Customer  | **CustomerID**  | Uniquely identifies each customer.             |
| Address   | **AddressID**   | Uniquely identifies each address.              |
| Product   | **ProductID**   | Uniquely identifies each product.              |
| Category  | **CategoryID**  | Uniquely identifies each category.             |
| Supplier  | **SupplierID**  | Uniquely identifies each supplier.             |
| Order     | **OrderID**     | Uniquely identifies each order.                |
| OrderItem | **OrderItemID** | Uniquely identifies each item within an order. |
| Payment   | **PaymentID**   | Uniquely identifies each payment.              |
| Delivery  | **DeliveryID**  | Uniquely identifies each delivery.             |

________________________________________
**3. Entity Attributes and Primary Keys**

3.1 The Customer entity stores information about customers who register before placing orders.

| Attribute        | Description                  | Key        |
| ---------------- | ---------------------------- | ---------- |
| CustomerID       | Unique customer identifier   | **PK**     |
| FullName         | Customer's full name         | —          |
| Email            | Customer's email address     | **Unique** |
| PhoneNumber      | Customer's phone number      | —          |
| RegistrationDate | Date the customer registered | —          |

________________________________________
**3.2 Address**

A customer can have multiple delivery addresses. Therefore, Address must be a separate entity.

| Attribute       | Description                                  | Key    |
| --------------- | -------------------------------------------- | ------ |
| AddressID       | Unique address identifier                    | **PK** |
| CustomerID      | Identifies the customer who owns the address | **FK** |
| DeliveryAddress | Customer's registered delivery address       | —      |

Relationship: Customer → Address = 1:M
________________________________________
**3.3 Product**

The Product entity stores the products sold by WitleShop.

| Attribute     | Description                     | Key    |
| ------------- | ------------------------------- | ------ |
| ProductID     | Unique product identifier       | **PK** |
| ProductName   | Name of the product             | —      |
| Description   | Description of the product      | —      |
| Price         | Price of the product            | —      |
| StockQuantity | Quantity currently in stock     | —      |
| CategoryID    | Identifies the product category | **FK** |
| SupplierID    | Identifies the product supplier | **FK** |

________________________________________
**3.4 Category**

The Category entity stores the categories to which products belong.

| Attribute    | Description                | Key    |
| ------------ | -------------------------- | ------ |
| CategoryID   | Unique category identifier | **PK** |
| CategoryName | Name of the category       | —      |
 
________________________________________
**3.5 Supplier**

The Supplier entity stores suppliers that provide products to WitleShop.

| Attribute    | Description                | Key    |
| ------------ | -------------------------- | ------ |
| SupplierID   | Unique supplier identifier | **PK** |
| SupplierName | Name of the supplier       | —      |

The case study only specifies that each product has a supplier. Therefore, SupplierName is sufficient for the ERD.
________________________________________
**3.6 Order**

The Order entity stores information about orders placed by customers.

**Order**
| Attribute   | Description                   | Key    |
| ----------- | ----------------------------- | ------ |
| OrderID     | Unique order identifier       | **PK** |
| CustomerID  | Customer who placed the order | **FK** |
| OrderDate   | Date the order was placed     | —      |
| OrderStatus | Current status of the order   | —      |
| TotalAmount | Total amount of the order     | —      |

The allowed order statuses are:

•	Pending 

•	Shipped 

•	Delivered 

•	Cancelled 
________________________________________
**3.7 **OrderItem****

An order can contain multiple products.

and:

A product can appear in multiple orders.

This creates a many-to-many (M:N) relationship between Order and Product.

A separate entity called OrderItem is therefore required to resolve the M:N relationship.

ORDER_ITEM

| Attribute   | Description                  | Key    |
| ----------- | ---------------------------- | ------ |
| OrderItemID | Unique order item identifier | **PK** |
| OrderID     | Identifies the order         | **FK** |
| ProductID   | Identifies the product       | **FK** |

The OrderItem entity allows the database to record which products belong to each order.
________________________________________
**3.8 Payment**

The Payment entity stores payment information for each order.

**PAYMENT**
| Attribute     | Description                         | Key    |
| ------------- | ----------------------------------- | ------ |
| PaymentID     | Unique payment identifier           | **PK** |
| OrderID       | Identifies the order being paid for | **FK** |
| PaymentDate   | Date payment was made               | —      |
| PaymentMethod | Method used for payment             | —      |
| PaymentStatus | Status of the payment               | —      |
| AmountPaid    | Amount paid                         | —      |

Payment methods are:

•Card

•EFT

•PayFast
________________________________________
**3.9 Delivery**

The Delivery entity stores information about the delivery of an order.

**DELIVERY**

| Attribute      | Description                                           | Key    |
| -------------- | ----------------------------------------------------- | ------ |
| DeliveryID     | Unique delivery identifier                            | **PK** |
| OrderID        | Identifies the order being delivered                  | **FK** |
| AddressID      | Identifies the customer's registered delivery address | **FK** |
| DeliveryDate   | Date of delivery                                      | —      |
| DeliveryStatus | Current delivery status                               | —      |
| CourierName    | Name of the courier                                   | —      |
| TrackingNumber | Delivery tracking number                              | —      |

The AddressID foreign key ensures that the delivery is linked to one of the customer's registered addresses.
________________________________________
**4. Identify Foreign Keys**

A foreign key (FK) is an attribute that links one entity to another entity's primary key.

| Entity    | Foreign Key    | References           |
| --------- | -------------- | -------------------- |
| Address   | **CustomerID** | Customer(CustomerID) |
| Product   | **CategoryID** | Category(CategoryID) |
| Product   | **SupplierID** | Supplier(SupplierID) |
| Order     | **CustomerID** | Customer(CustomerID) |
| OrderItem | **OrderID**    | Order(OrderID)       |
| OrderItem | **ProductID**  | Product(ProductID)   |
| Payment   | **OrderID**    | Order(OrderID)       |
| Delivery  | **OrderID**    | Order(OrderID)       |
| Delivery  | **AddressID**  | Address(AddressID)   |

________________________________________
**5. Identify Relationships**

The following relationships exist in the WitleShop database.

Relationship 1: Customer – Address

A customer can have multiple delivery addresses.

Cardinality: 1:M

Customer 1 ───────── M Address

One customer can have many addresses, but each address belongs to one customer.
________________________________________
**Relationship 2: Customer – Order**

A customer can place multiple orders.

Cardinality: 1:M

Customer 1 ───────── M Order

One customer can place many orders, but each order belongs to one customer.
________________________________________
**Relationship 3: Category – Product**

Each product belongs to one category, while a category can contain many products.

Cardinality: 1:M

Category 1 ───────── M Product
________________________________________
**Relationship 4: Supplier – Product**

Each product is supplied by one supplier, while a supplier can supply many products.

Cardinality: 1:M

Supplier 1 ───────── M Product
________________________________________
**Relationship 5: Order – Product**

An order can contain multiple products, and a product can appear in multiple orders.

Cardinality: M:N

Order M ───────── N Product

A direct M:N relationship is not normally implemented directly in a relational database. Therefore, the OrderItem entity is used.

The relationship becomes:

Order 1 ───────── M OrderItem M ───────── 1 Product
________________________________________
**Relationship 6: Order – Payment**

Each order has one payment record, and each payment belongs to one order.

Cardinality: 1:1

Order 1 ───────── 1 Payment
________________________________________
**Relationship 7: Order – Delivery**

Each order has one delivery record, and each delivery belongs to one order.

Cardinality: 1:1

Order 1 ───────── 1 Delivery
________________________________________
**Relationship 8: Address – Delivery**

A delivery must be linked to one of the customer's registered addresses.

Cardinality: 1:M

Address 1 ───────── M Delivery

One registered address may be used for deliveries for multiple orders, while each delivery uses one address.
________________________________________
**6. Cardinality Summary**

| Relationship        | Cardinality | Explanation                                                              |
| ------------------- | ----------- | ------------------------------------------------------------------------ |
| Customer → Address  | **1:M**     | One customer can have multiple addresses.                                |
| Customer → Order    | **1:M**     | One customer can place multiple orders.                                  |
| Category → Product  | **1:M**     | One category can contain many products.                                  |
| Supplier → Product  | **1:M**     | One supplier can supply many products.                                   |
| Order → OrderItem   | **1:M**     | One order can contain multiple order items.                              |
| Product → OrderItem | **1:M**     | One product can appear in multiple order items.                          |
| Order → Product     | **M:N**     | Orders can contain many products and products can appear in many orders. |
| Order → Payment     | **1:1**     | Each order has one payment.                                              |
| Order → Delivery    | **1:1**     | Each order has one delivery.                                             |
| Address → Delivery  | **1:M**     | An address can be used for multiple deliveries.                          |



**7. Complete ERD**

The following is the complete logical structure of the WitleShop ERD.

<img width="517" height="707" alt="WitleShop_Database_ERD " src="https://github.com/user-attachments/assets/b1d24d27-27a5-4a8f-9e90-48b231f3f552" />








**8. Final Entity List**

The completed WitleShop database therefore contains:
| Entity        | PK          | Main FKs               |
| ------------- | ----------- | ---------------------- |
| **Customer**  | CustomerID  | —                      |
| **Address**   | AddressID   | CustomerID             |
| **Category**  | CategoryID  | —                      |
| **Supplier**  | SupplierID  | —                      |
| **Product**   | ProductID   | CategoryID, SupplierID |
| **Order**     | OrderID     | CustomerID             |
| **OrderItem** | OrderItemID | OrderID, ProductID     |
| **Payment**   | PaymentID   | OrderID                |
| **Delivery**  | DeliveryID  | OrderID, AddressID     |

		
**10.Conclusion**

The WitleShop Online Retail System requires nine entities to represent the business requirements: Customer, Address, Product, Category, Supplier, Order, OrderItem, Payment and Delivery.

Primary keys are used to uniquely identify records within each entity, while foreign keys are used to establish relationships between entities.

The database contains several one-to-many (1:M) relationships, including Customer to Order, Customer to Address, Category to Product and Supplier to Product. It also contains two one-to-one (1:1) relationships, namely Order to Payment and Order to Delivery.

The relationship between Order and Product is a many-to-many (M:N) relationship because an order can contain multiple products and a product can appear in multiple orders. This relationship is resolved using the OrderItem entity.

The resulting ERD provides a complete database structure that satisfies the requirements given for the WitleShop Online Retail System.


# Nurah-Galiem-SQL-Assignment
## Swize Coffee - SQL Analysis

## Project Overview

This project answers eight business questions from the Sizwe Coffee year-end review using SQL (PostgreSQL dialect, executed in DuckDB).

Business context. Sizwe Coffee (Pty) Ltd is a coffee roastery and wholesale supplier based in Isando, Johannesburg, with a second distribution centre in Epping, Cape Town. It sells to about 1,400 business customers through two channels, Wholesale (about 70% of revenue) and Subscription (about 30%). The financial year runs 1 July to 30 June; the data covers FY2024 (1 Jul 2023 - 30 Jun 2024) and FY2025 (1 Jul 2024 - 30 Jun 2025). Revenue was R441.0m in FY2024 and R480.0m in FY2025.

The eight questions (asked by Nomsa Dlamini, Financial Director, and Bongani Twala, National Sales Manager):

1. Channel performance - FY2024 vs FY2025 revenue and growth by channel

2. Profit by product line - revenue, COGS, gross profit and margin

3. The collections problem - settlement speed and outstanding value by channel

4. The ten largest customers by FY2025 revenue

5. Top Wholesale customers who have never received a trade promotion

6. Sales representatives against monthly target

7. Monthly revenue with month-on-month change and a rolling 3-month average

8. Why gross margin fell from 34.7% to 33.0%

| Table | Rows | Used in |
|---|---|---|
| customers | 1,400 | 3, 4, 5 |
| products | 23 | 2, 8 |
| sales_orders | 48,144 | 1, 4, 5, 6, 7, 8 |
| sales_lines | 168,172 | 1, 2, 4, 5, 6, 7, 8 |
| ar_ledger | 48,144 | 3 |
| reps | 18 | 4, 6 |
| trade_promotions | 640 | 5 |
| rep_visits, vendors | - | not needed |

Relationships: `sales_orders.customer_id -> customers.customer_id`; `sales_orders.order_id -> sales_lines.order_id`; `sales_lines.sku -> products.sku`; `customers.rep_id` / `sales_orders.rep_id -> reps.rep_id`; `ar_ledger.customer_id -> customers.customer_id`; `trade_promotions.customer_id -> customers.customer_id`.

## Skills demonstrated

| Technique | Where |
|---|---|
| Inner joins across 3-4 tables | Tasks 1-5, 8 |
| Conditional aggregation (`SUM(CASE WHEN ...)`) to pivot FY columns | Task 1 |
| `GROUP BY` aggregation, margin calculations | Tasks 2, 3 |
| `LEFT JOIN` + `COALESCE` to keep rows with no match | Tasks 4, 6 |
| Filter in the `ON` clause to preserve outer-join rows | Task 6 |
| `NOT EXISTS` anti-join (NULL-safe) | Task 5 |
| CTEs | Tasks 1, 7, 8 |
| Window functions: `LAG`, rolling `AVG ... ROWS BETWEEN`, `ROW_NUMBER`, `SUM() OVER (PARTITION BY)` | Tasks 7, 8 |
| Date functions (`DATE_TRUNC`, `DATEDIFF`) | Tasks 3, 7 |
| `ORDER BY` / `LIMIT` ranking | Tasks 2, 4, 5, 6 |

## How to run

1. In Databricks, go to **Catalog > Create table > Upload file** and upload each `sizwe_*.csv` (customers, products, sales_orders, sales_lines, ar_ledger, reps, trade_promotions). Keep the table names identical to the file names without the `sizwe_` prefix, e.g. `sizwe_sales_lines.csv` -> `sales_lines`.

2. In the upload screen tick **First row contains header** and make sure column types are inferred (dates as DATE, amounts as DOUBLE/DECIMAL), not left as STRING.

3. Open the SQL Editor, select your catalog/schema (`USE schema_name;`) and run each query in `queries.sql` in order. Each query is preceded by its task number, with written answers in comments beneath it.
4. 
Databricks-specific note: Task 3 uses `DATEDIFF(end, start)` for days to settle, because subtracting two dates returns an interval in Databricks SQL.

## Key insights

**For Nomsa (Finance)**

- **Growth is even across channels.** Wholesale grew 8.85% (R308.2m to R335.4m) and Subscription 8.84% (R132.8m to R144.6m); total revenue rose R441.0m to R480.0m.
- **Collections are the real problem and it is all Wholesale.** Subscription pays in 3.8 days. Wholesale averages 68.7 days against 60-day terms and holds R87.8m of the R88.6m outstanding (3,454 open invoices). Average days to settle worsened from 56.9 (FY2024) to 84.1 (FY2025), and every open invoice is from FY2025. Independent Cafes carry the largest open balance (about R36.7m). The largest account, Halvane Retail Group, has about R10.7m outstanding against a R6m credit limit.
- **The margin decline is a mix effect, not a pricing or cost problem.** Each line's margin is flat year on year (Bulk Commercial 19.89% to 19.91%, House Blend 38.32% to 38.34%, Single Origin 44.24% to 44.31%). Bulk Commercial, the lowest-margin line, grew 46% (R110.3m to R161.5m) and its revenue share rose from 25.0% to 33.7%, while the other four lines lost R12.2m combined. Applying FY2024 line margins to the FY2025 mix reproduces 33.0%.
- **Profit is concentrated differently from revenue.** House Blend earns the most gross profit (R107.1m); Single Origin has the best margin (44.3%); Bulk Commercial is the second-largest line by revenue (R271.8m) but only 19.9% margin.
- **Seasonality is strong.** Revenue declines from July to December and recovers from January to a June peak; December is the quietest month (R29.9m in 2023, R32.6m in 2024, roughly -13% on November).

**For Bongani (Sales)**
- **Customer concentration.** Halvane Retail Group generated R38.4m in FY2025 (about 8% of revenue), more than 11x the next account (Highveld Deli 85 at R3.4m).
- **Promotion gap.** The top three Wholesale customers with no promotion are Umhlanga Fresh 108 (R6.2m), Ridgeway Foods 308 (R4.4m) and Kalahari Kitchen 42 (R4.4m); I recommend a structured promotion and a rep review for them.
- **Rep performance.** 16 of 18 reps beat monthly target in FY2025 (Karabo van Wyk 250%, Kagiso Mkhize 250%); Sipho Steyn (98.0%) and Johan Naidoo (77.6%) fall short. Combined targets of R25.4m/month against roughly R40m actual suggest targets need resetting.


-- ============================================================================
-- Sizwe Coffee - SQL Assignment (Databricks SQL; also close to PostgreSQL/DuckDB)

--FY2024 = orders placed 2023-07-01 to 2024-06-30 | FY2025 = after 2024-06-30
-- ============================================================================

-- Task 1: Channel performance
WITH channel_fy AS (
    SELECT
        o.channel,
        SUM(CASE WHEN o.order_date <= DATE '2024-06-30' THEN sl.line_revenue ELSE 0 END) AS fy2024_revenue,
        SUM(CASE WHEN o.order_date >  DATE '2024-06-30' THEN sl.line_revenue ELSE 0 END) AS fy2025_revenue
    FROM sales_orders o
    JOIN sales_lines  sl ON sl.order_id = o.order_id
    GROUP BY o.channel
)

SELECT
    channel,
    ROUND(fy2024_revenue, 2) AS fy2024_revenue,
    ROUND(fy2025_revenue, 2) AS fy2025_revenue,
    ROUND(100.0 * (fy2025_revenue - fy2024_revenue) / fy2024_revenue, 2) AS growth_pct
FROM channel_fy
ORDER BY channel;

-- Answer: Both channels grew by almost the same rate: Wholesale rose 8.85% (R308.2m to R335.4m) and Subscription 8.84% (R132.8m to R144.6m). Total revenue went from R441.0m to R480.0m, so the 70/30 channel split is unchanged and growth is not coming from either channel ahead of the other. (Orders.channel and customers.channel agree on every order - 0 mismatches - because a customer belongs to one channel.)


-- Task 2: Where the profit actually comes from
SELECT
    p.product_line,
    ROUND(SUM(sl.line_revenue), 2)                                   AS revenue,
    ROUND(SUM(sl.cogs), 2)                                           AS cost_of_goods,
    ROUND(SUM(sl.line_revenue - sl.cogs), 2)                         AS gross_profit,
    ROUND(100.0 * SUM(sl.line_revenue - sl.cogs) / SUM(sl.line_revenue), 2) AS gross_margin_pct
FROM sales_lines sl
JOIN products    p ON p.sku = sl.sku
GROUP BY p.product_line
ORDER BY gross_profit DESC;

-- Answer: House Blend earns the most gross profit (R107.1m) but it is not the highest-margin line: Single Origin earns the best margin (44.3%) on a much smaller revenue base (R75.3m profit). Bulk Commercial is the second-largest line by revenue (R271.8m) yet earns only a 19.9% margin, so it ranks third on profit.


-- Task 3: The collections problem
SELECT
    c.channel,
    COUNT(*)                                                         AS invoices,
    COUNT(a.settlement_date)                                         AS settled,
    COUNT(*) - COUNT(a.settlement_date)                              AS still_open,
    ROUND(AVG(DATEDIFF(a.settlement_date, a.invoice_date)), 1)                AS avg_days_to_settle,
    ROUND(SUM(a.invoice_amount - a.amount_settled), 2)               AS outstanding_value
FROM ar_ledger a
JOIN customers c ON c.customer_id = a.customer_id
GROUP BY c.channel
ORDER BY c.channel;

-- Answer: Subscription customers pay almost immediately (3.8 days on average, 44 open invoices worth R0.75m), while Wholesale takes 68.7 days on average against 60-day terms and holds 3,454 open invoices worth R87.8m, about 99% of everything outstanding. Splitting Wholesale by year shows the slowdown Nomsa suspects: average days to settle rose from 56.9 in FY2024 to 84.1 in FY2025, and every open invoice is from FY2025. I would investigate Wholesale first, starting with Independent Cafes, which carry the largest outstanding balance (about R36.7m). (Note the average only covers settled invoices, so it underestimates the true delay.)

-- Task 4: The ten accounts that matter most (FY2025)

-- LEFT JOIN to reps so a customer without a sales rep is not dropped.
SELECT
    c.trading_name,
    c.segment,
    c.province,
    COALESCE(r.rep_name, 'Unassigned')  AS sales_rep,
    ROUND(SUM(sl.line_revenue), 2)      AS fy2025_revenue
FROM customers    c
JOIN sales_orders o  ON o.customer_id = c.customer_id
                    AND o.order_date  > DATE '2024-06-30'
JOIN sales_lines  sl ON sl.order_id   = o.order_id
LEFT JOIN reps    r  ON r.rep_id      = c.rep_id
GROUP BY c.customer_id, c.trading_name, c.segment, c.province, r.rep_name
ORDER BY fy2025_revenue DESC
LIMIT 10;

-- Task 5: A commercial gap - top Wholesale customers with no trade promotion
-- Revenue is across the full two years. NOT EXISTS is NULL-safe.
SELECT
    c.trading_name,
    c.segment,
    c.province,
    ROUND(SUM(sl.line_revenue), 2) AS total_revenue
FROM customers    c
JOIN sales_orders o  ON o.customer_id = c.customer_id
JOIN sales_lines  sl ON sl.order_id   = o.order_id
WHERE c.channel = 'Wholesale'
  AND NOT EXISTS (SELECT 1 FROM trade_promotions tp WHERE tp.customer_id = c.customer_id)
GROUP BY c.customer_id, c.trading_name, c.segment, c.province
ORDER BY total_revenue DESC
LIMIT 15;

-- Answer: I would recommend putting the top three (Umhlanga Fresh 108, Ridgeway Foods 308 and Kalahari Kitchen 42 - each R4.4m-R6.2m over two years) on a structured promotion such as a volume rebate, with their reps booking a review visit, because they are large accounts getting no commercial support and are at risk of being poached by competitors.

-- Task 6: Are the sales representatives hitting target?

-- Driven from reps with LEFT JOINs (date filter in the ON clause) so every rep appears.
SELECT
    r.rep_name,
    r.territory,
    r.target_monthly,
    ROUND(COALESCE(SUM(sl.line_revenue), 0) / 12, 2)                      AS fy2025_monthly_avg,
    ROUND(100.0 * COALESCE(SUM(sl.line_revenue), 0) / 12 / r.target_monthly, 1) AS pct_of_target
FROM reps r
LEFT JOIN sales_orders o  ON o.rep_id = r.rep_id
                         AND o.order_date > DATE '2024-06-30'
LEFT JOIN sales_lines  sl ON sl.order_id = o.order_id
GROUP BY r.rep_id, r.rep_name, r.territory, r.target_monthly
ORDER BY pct_of_target DESC;

-- Answer: 16 of 18 reps average above target in FY2025 (Karabo van Wyk and Kagiso Mkhize at about 250%); only Sipho Steyn (98.0%) and Johan Naidoo (77.6%) fall short. Targets summing to R25.4m a month against about R40m actual suggest targets are stale and should be reset.

-- Task 7: The shape of the year

-- Rolling average is NULL for the first two months (fewer than 3 months of history).
WITH monthly AS (
    SELECT
        DATE_TRUNC('month', o.order_date)::date AS month,
        SUM(sl.line_revenue)                    AS revenue
    FROM sales_orders o
    JOIN sales_lines  sl ON sl.order_id = o.order_id
    GROUP BY 1
)
SELECT
    month,
    ROUND(revenue, 2) AS revenue,
    ROUND(100.0 * (revenue - LAG(revenue) OVER (ORDER BY month))
          / LAG(revenue) OVER (ORDER BY month), 2) AS mom_change_pct,
    CASE WHEN ROW_NUMBER() OVER (ORDER BY month) >= 3
         THEN ROUND(AVG(revenue) OVER (ORDER BY month ROWS BETWEEN 2 PRECEDING AND CURRENT ROW), 2)
    END AS rolling_3m_avg
FROM monthly
ORDER BY month;

-- Answer: Yes, there is a clear and repeating seasonal pattern: revenue falls from July to December in both years, then climbs steadily from January to a June peak. The quietest month is December (R29.9m in Dec 2023, R32.6m in Dec 2024), with a drop of about 13% on November each year.

-- Task 8: Why has the margin moved?

WITH line_fy AS (
    SELECT
        p.product_line,
        CASE WHEN o.order_date <= DATE '2024-06-30' THEN 'FY2024' ELSE 'FY2025' END AS fy,
        SUM(sl.line_revenue) AS revenue,
        SUM(sl.cogs)         AS cogs
    FROM sales_lines  sl
    JOIN sales_orders o ON o.order_id = sl.order_id
    JOIN products     p ON p.sku      = sl.sku
    GROUP BY 1, 2
)
SELECT
    product_line,
    fy,
    ROUND(revenue, 2)                                              AS revenue,
    ROUND(100.0 * (revenue - cogs) / revenue, 2)                   AS gross_margin_pct,
    ROUND(100.0 * revenue / SUM(revenue) OVER (PARTITION BY fy), 2) AS share_of_revenue_pct
FROM line_fy
ORDER BY product_line, fy;

-- Answer: The decline is a product-mix effect, not a pricing or cost problem. Every line's own margin is essentially unchanged between years (Bulk Commercial 19.89% to 19.91%, House Blend 38.32% to 38.34%, Single Origin 44.24% to 44.31%, Capsules 39.01% to 38.79%, Decaf 35.85% to 35.81%). What changed is the mix: Bulk Commercial, the lowest-margin line at about 19.9%, grew from R110.3m to R161.5m (+46%) and its share of revenue rose from 25.0% to 33.7%, while every other line's revenue shrank and its share fell. Bulk Commercial added R51.2m while the other four lines lost R12.2m combined, so all of the R39.0m growth came from the thinnest-margin line. Applying FY2024 line margins to FY2025 revenue mix gives 33.0%, exactly the reported FY2025 margin.
