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


# SQL-Assignment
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



**Please find Queries SQL linkbelow:**


[Queries - SQL (1).sql](https://github.com/user-attachments/files/35605168/Queries.-.SQL.1.sql)


# Power BI - Project
## Swize Coffee 

## Sizwe Coffee: Commercial and Receivables Report (Power BI)


Witle Plus Power BI Project, issued October 2026. One Power BI report to replace Sizwe Coffee's two-day Excel pack, for Nomsa Dlamini (Financial Director) and Bongani Twala (National Sales Manager).

**Data:** eight CSVs, 1 Jul 2023 to 30 Jun 2025. Financial year ends 30 June (FY24 = Jul 2023 to Jun 2024, FY25 = Jul 2024 to Jun 2025).
**Control total:** Revenue and Invoiced Value both equal **R921,000,020.82**.

## Contents and status

| # | Deliverable | Status |
|---|---|---|
| 1 | Part 1: star schema model | Designed and documented. Build steps below. |
| 2 | Part 2: measures | Written (DAX below). Values verified in Python. |
| 3 | Part 3: four-page report | Specified page by page. **Build in Power BI Desktop and add screenshots.** |
| 4 | Part 4: memo | Done (below). |
| 5 | Model note | Done (below). |
| 6 | `Sizwe_Commercial_YourName.pbix` | **Not included. Needs Power BI Desktop.** |

---

## Part 1: Build the model

### 1.1 Tables: facts, dimensions, and what is left out

| Table | Role | Grain | Notes |
|---|---|---|---|
| Sales | Fact | One SKU on one order (168,172 rows) | Sales lines with the order header merged in (order date, customer, rep, channel). |
| Invoices | Fact | One invoice (48,144) | AR ledger. |
| Visits | Fact | One visit (9,400) | Needed for the "visits versus revenue" question on page 3. |
| Date | Dimension | One day | Built in DAX, 1 Jul 2023 to 30 Jun 2025. |
| Customers | Dimension | 1,400 | Channel, province, segment, credit limit. |
| Products | Dimension | 23 | Product line, pack size. |
| Reps | Dimension | 18 | Territory, monthly target. |
| Ageing Buckets, As At | Helper tables | | Disconnected, drive the ageing measures. |

**Left out: trade promotions** (640 rows, R12.2m cost). No question in the brief needs it, and its grain (customer, SKU, start to end date range) does not join to Date without a many-to-many range relationship. It would be the first addition if promotion uplift were asked for.
**Sales Orders is folded into Sales** rather than kept as a header table: every order has one customer, date, rep and channel, so keeping it separate only adds a second hop. All orders have status Delivered, so status is dropped.

**Power Query steps**

1. Sales: load `sizwe_sales_lines`, merge `sizwe_sales_orders` on `order_id` (inner), expand `customer_id, order_date, rep_id, channel`. Remove `delivery_date` and `status`. Money columns as Fixed decimal, dates as Date.
2. Invoices: load `sizwe_ar_ledger`, dates as Date. **Keep the nulls in settlement_date**: a blank settlement date is what "open" means.
3. Customers, Products, Reps, Visits: load as is.
4. Do not load `sizwe_trade_promotions`.
5. Rename columns to business names (Sales[Line Revenue], Invoices[Invoice Amount], Customers[Customer Name], Reps[Monthly Target], and so on).

### 1.2 Date dimension

```dax
Date =
ADDCOLUMNS (
    CALENDAR ( DATE ( 2023, 7, 1 ), DATE ( 2025, 6, 30 ) ),
    "Year", YEAR ( [Date] ),
    "Month Number", MONTH ( [Date] ),
    "Month Name", FORMAT ( [Date], "mmmm" ),
    "Month Year", FORMAT ( [Date], "mmm yyyy" ),
    "Month Year Sort", YEAR ( [Date] ) * 100 + MONTH ( [Date] ),
    "Calendar Quarter", "Q" & ROUNDUP ( MONTH ( [Date] ) / 3, 0 ),
    "Financial Year", "FY" & ( YEAR ( [Date] ) + IF ( MONTH ( [Date] ) >= 7, 1, 0 ) ),
    "Financial Quarter", "Q" & ( INT ( MOD ( MONTH ( [Date] ) - 7, 12 ) / 3 ) + 1 ),
    "FY Start", DATE ( YEAR ( [Date] ) - IF ( MONTH ( [Date] ) < 7, 1, 0 ), 7, 1 )
)
```

Mark as date table on `[Date]`. Sort `Month Year` by `Month Year Sort` and `Month Name` by `Month Number`. Check: 731 rows.

### 1.3 Relationships (all one-to-many, single direction)

| From (one) | To (many) | Active |
|---|---|---|
| Date[Date] | Sales[Order Date] | Yes |
| Date[Date] | Invoices[Invoice Date] | Yes |
| Date[Date] | Invoices[Due Date], Invoices[Settlement Date] | No |
| Date[Date] | Visits[visit_date] | Yes |
| Customers[customer_id] | Sales, Invoices, Visits | Yes |
| Products[sku] | Sales[sku] | Yes |
| Reps[rep_id] | Sales[rep_id], Visits[rep_id] | Yes |

**No bidirectional relationships.** Customers[rep_id] is hidden and not related to Reps: it equals the rep on every order (0 mismatches in 48,144), and a second path would make Reps ambiguous. An optional descriptive column gives the account manager without a relationship:

```dax
Account Manager = LOOKUPVALUE ( Reps[Rep Name], Reps[rep_id], Customers[rep_id] )
```

### 1.4 The invoice-to-order problem

Invoices and orders share no key, but they share Customers and Date, so both facts are joined through those dimensions. At that level the two sides agree: every customer has the same number of invoices as orders (0 of 1,400 differ) and the same total value, and every order's channel equals its customer's channel.

- **What this allows:** revenue against billing and cash by customer, month, financial year, channel, province and segment, and the ageing matrix split by channel.
- **What it prevents:** anything at invoice-to-order level: days to settle by product line, margin on an overdue invoice, which order an unpaid invoice relates to.
- **Considered and not built:** a derived key (customer + date + amount). It would work on this data (no amount ties), but 549 customers have more than one invoice on the same day and it relies on exact decimal equality.
- Channel is read from Customers, because the ledger does not carry it.

### 1.5 Tidy the model

- Hide every key column (customer_id, sku, rep_id, order_id, invoice_no and the date keys).
- Business-language names, data types set, currency format `R #,##0.00` on money, thousands separators on counts.
- Summarization set to **Don't summarize** on IDs, Credit Limit, Monthly Target, Unit Price, Payment Terms.

### 1.6 Prove it

On a blank page, two cards: **Revenue** and **Invoiced Value**. Both must read **R921,000,020.82**.

> **TODO (Power BI Desktop):** add a screenshot as `screenshots/01_control_total.png`.

---

## Part 2: The measures

### Trading

```dax
Revenue = SUM ( Sales[Line Revenue] )
Units Sold = SUM ( Sales[Units] )
COGS = SUM ( Sales[COGS] )
Gross Profit = [Revenue] - [COGS]
Gross Margin % = DIVIDE ( [Gross Profit], [Revenue] )
Orders = DISTINCTCOUNT ( Sales[order_id] )
Average Order Value = DIVIDE ( [Revenue], [Orders] )
Active Customers = DISTINCTCOUNT ( Sales[customer_id] )
```

### Over time

```dax
Revenue PY = CALCULATE ( [Revenue], SAMEPERIODLASTYEAR ( 'Date'[Date] ) )

Revenue YoY % = DIVIDE ( [Revenue] - [Revenue PY], [Revenue PY] )

Revenue FYTD =
VAR d = MAX ( 'Date'[Date] )
VAR s = MAXX ( FILTER ( ALL ( 'Date' ), 'Date'[Date] = d ), 'Date'[FY Start] )
RETURN
    CALCULATE ( [Revenue], REMOVEFILTERS ( 'Date' ), DATESBETWEEN ( 'Date'[Date], s, d ) )

Gross Margin % PY = CALCULATE ( [Gross Margin %], SAMEPERIODLASTYEAR ( 'Date'[Date] ) )

Gross Margin Change (pp) =
IF ( NOT ISBLANK ( [Gross Margin % PY] ), ( [Gross Margin %] - [Gross Margin % PY] ) * 100 )
-- format: +0.0" pp";-0.0" pp"
```

FY24 has no prior year in the data, so these return blank there (correct, not zero).

### Mix

```dax
Revenue % of Total =
DIVIDE (
    [Revenue],
    CALCULATE ( [Revenue], ALLSELECTED ( Products[Product Line] ), ALLSELECTED ( Customers[Channel] ) )
)
```

### Receivables

```dax
Invoiced Value = SUM ( Invoices[Invoice Amount] )
Settled Value = SUM ( Invoices[Amount Settled] )

Open Balance =
CALCULATE (
    SUM ( Invoices[Invoice Amount] ) - SUM ( Invoices[Amount Settled] ),
    Invoices[Settlement Date] = BLANK ()
)

Open Invoices = CALCULATE ( COUNTROWS ( Invoices ), Invoices[Settlement Date] = BLANK () )

Avg Days to Settle =
AVERAGEX (
    FILTER ( Invoices, NOT ISBLANK ( Invoices[Settlement Date] ) ),
    DATEDIFF ( Invoices[Invoice Date], Invoices[Settlement Date], DAY )
)

Weighted Days to Settle =
VAR t = FILTER ( Invoices, NOT ISBLANK ( Invoices[Settlement Date] ) )
RETURN
    DIVIDE (
        SUMX ( t, DATEDIFF ( Invoices[Invoice Date], Invoices[Settlement Date], DAY ) * Invoices[Invoice Amount] ),
        SUMX ( t, Invoices[Invoice Amount] )
    )
```

**Fair-reading version** (used on the report page; see the memo's limitation):

```dax
Data Extract Date = CALCULATE ( MAX ( Invoices[Settlement Date] ), ALL ( Invoices ) )   -- 30 Jun 2025

Weighted Days to Settle (Reported) =
VAR cutoff = [Data Extract Date] - 150
VAR t = FILTER ( Invoices, NOT ISBLANK ( Invoices[Settlement Date] ) && Invoices[Invoice Date] <= cutoff )
RETURN
    DIVIDE (
        SUMX ( t, DATEDIFF ( Invoices[Invoice Date], Invoices[Settlement Date], DAY ) * Invoices[Invoice Amount] ),
        SUMX ( t, Invoices[Invoice Amount] )
    )
```

Build `Avg Days to Settle (Reported)` the same way.

### Sales performance

```dax
Rep Target =
VAR months = DISTINCTCOUNT ( 'Date'[Month Year Sort] )
RETURN
    SUMX ( VALUES ( Reps[rep_id] ), CALCULATE ( MAX ( Reps[Monthly Target] ) ) ) * months

Rep Attainment % = DIVIDE ( [Revenue], [Rep Target] )
```

The target is a monthly figure on the rep row, so a plain SUM would return one month's target whatever the period. Multiplying by the distinct months in the filter gives 12 for a financial year, 3 for a quarter, 1 for a month, and still totals correctly by territory.

### Ageing: a separate table plus a measure, not a column

A calculated column is computed at refresh against a fixed date and cannot respond to a slicer. A disconnected bucket table plus a measure can, and the `Sort` column keeps the buckets in the right order on the axis.

```dax
Ageing Buckets =
DATATABLE (
    "Bucket", STRING, "Sort", INTEGER, "Min Days", INTEGER, "Max Days", INTEGER,
    { { "Current", 1, -9999, 0 }, { "1-30", 2, 1, 30 }, { "31-60", 3, 31, 60 },
      { "61-90", 4, 61, 90 }, { "90+", 5, 91, 9999 } }
)

As At = CALENDAR ( DATE ( 2023, 7, 1 ), DATE ( 2025, 6, 30 ) )   -- disconnected, single-select slicer

As At Date = SELECTEDVALUE ( 'As At'[Date], [Data Extract Date] )

Ageing Balance =
VAR asAt = [As At Date]
VAR lo = MIN ( 'Ageing Buckets'[Min Days] )
VAR hi = MAX ( 'Ageing Buckets'[Max Days] )
RETURN
    SUMX (
        FILTER (
            Invoices,
            Invoices[Invoice Date] <= asAt
                && ( ISBLANK ( Invoices[Settlement Date] ) || Invoices[Settlement Date] > asAt )
                && DATEDIFF ( Invoices[Due Date], asAt, DAY ) >= lo
                && DATEDIFF ( Invoices[Due Date], asAt, DAY ) <= hi
        ),
        Invoices[Invoice Amount]
    )

Overdue Balance = CALCULATE ( [Ageing Balance], 'Ageing Buckets'[Sort] > 1 )

Max Days Past Due =
VAR asAt = [As At Date]
RETURN
    MAXX (
        FILTER ( Invoices, Invoices[Invoice Date] <= asAt && ( ISBLANK ( Invoices[Settlement Date] ) || Invoices[Settlement Date] > asAt ) ),
        DATEDIFF ( Invoices[Due Date], asAt, DAY )
    )

Credit Utilisation % = DIVIDE ( [Open Balance], MAX ( Customers[Credit Limit] ) )
```

### Reference values to check your build

| Check | Expected |
|---|---|
| Revenue / Invoiced Value (all) | R921,000,020.82 both |
| Revenue FY24 / FY25 | R441.0m / R480.0m, YoY +8.8% |
| Gross Margin % FY24 / FY25 | 34.7% / 33.0%, change -1.7 pp |
| Bulk Commercial share FY24 / FY25 | 25.0% / 33.6%; margin 19.9% in both years |
| Open Balance / Open Invoices at 30 Jun 2025 | R88.6m / 3,498 |
| Overdue Balance at 30 Jun 2025 | R25.9m on 1,059 invoices |
| Ageing at 30 Jun 2025 | Current R62.7m, 1-30 R21.2m, 31-60 R4.5m, 61-90 R0.2m, 90+ nil |
| Avg / Weighted Days to Settle, FY24 | 35.8 / 41.1 |
| Avg / Weighted, FY25 (Reported: invoices to 31 Jan 2025) | 52.2 / 59.4 |
| Wholesale days to settle, Jul-Dec 2023 / Oct 2024-Jan 2025 | 51.4 / 88.0 |

---

## Part 3: The report

Four pages, laptop size, no scrolling. Every visual title says what it shows. Values in millions with one decimal, percentages to one decimal.

**Colour rules.** Wholesale is navy and Subscription is amber on every page. Green and red only for variance. Everything else neutral grey.

**Slicers.** Financial Year and Month synced across pages 1 to 3, deliberately **not** on page 4. Channel synced on all pages. Page 4 has its own single-select As At date (default 30 Jun 2025), because the period slicer filters invoice dates while as-at is a point in time.

### Page 1: How are we trading?
Cards: Revenue, Gross Margin %, Revenue YoY %, Gross Margin Change (pp). Line chart: Revenue by Month Year with Revenue PY. Opens on FY25: R480.0m, up 8.8%, margin down 1.7 pp.

### Page 2: What are we selling, and to whom?
Bar of Revenue by product line with Gross Margin % labels; 100% stacked column of Revenue % of Total by financial year and line; scatter of share change against margin. Bulk Commercial rose from 25% to 34% of revenue at a 19.9% margin while every other line (36% to 44%) lost share. No line's own margin moved, so the whole 1.7 pp fall is mix.

### Page 3: Who is selling it?
Rep Attainment % bar with a 100% line; territory bar; top 10 customers table; visits against revenue by rep. Every territory beat its 24-month target (133% to 186%). Halvane Retail Group is 8.0% of revenue and takes Kagiso Mkhize (R-001) to 240%; without it he is at 86%.

### Page 4: Where is our cash?
Matrix: channel by ageing bucket. Line chart: Weighted Days to Settle (Reported) by month and channel, ending Jan 2025, with the footnote "Invoices raised after 31 Jan 2025 are excluded: too many are still unpaid to give a fair average." Top 25 collections list (customer, province, account manager, overdue balance, open balance, credit limit, max days past due, credit utilisation). Cards: Open Balance, Overdue Balance, Weighted Days to Settle (Reported).

---

## Part 4: Memo to Nomsa Dlamini

### Wholesale customers now pay 37 days later: the cause is our January 2024 terms change

**To:** Nomsa Dlamini, Financial Director **From:** [Your name] **Basis:** ledger and sales data, 1 Jul 2023 to 30 Jun 2025, debtors as at 30 Jun 2025

**What moved.** Wholesale customers now take about **37 days longer to pay**. Invoices raised July to December 2023 were settled in **51 days** on average; invoices raised October 2024 to January 2025 took **88 days** (+71%). It started with January 2024 invoices and rose every month until it levelled off at 88 to 89 days in November 2024. Subscription is unchanged at about 4 days. Across the whole book the value-weighted figure went from 36.9 to 62.5 days. FY25 wholesale revenue runs at roughly R0.92m a day, so the extra 37 days ties up about **R34m** of additional cash (my estimate: revenue per day multiplied by extra days). At 30 Jun 2025 the book stands at R88.6m open, of which R25.9m (1,059 invoices) is past due, R4.7m of it by more than 30 days.

**Why: we decided it, customers did not drift.** On 1 January 2024 the due date on every Wholesale invoice moved from **30 to 60 days**: all 7,236 invoices raised before it carry 30 days and all 21,708 raised since carry 60, with no exceptions. Subscription terms never changed. Three things say this is policy rather than slower payers: (1) the change lands on one date and only in the channel it applied to; (2) it is systemic, since all 600 Wholesale accounts slowed (the average account by 36 days, the least affected by 13), whereas deteriorating behaviour would show up in a subset; (3) measured against the due date, customers paid **21 days late** on 30-day terms before and **28 days late** on 60-day terms after. So of the 37 extra days, about 30 are the extension itself and about 7 (a fifth) is genuine additional lateness. That 7 is worth a conversation, and the 11-month climb suggests customers drifted onto the new terms gradually.

**Which number to report: Weighted Days to Settle.** On invoices raised up to January 2025 (see the limitation below), FY24 to FY25 moved from 35.8 to 52.2 days on the simple average and from **41.1 to 59.4** on the value-weighted measure. The gap exists because the simple average counts every invoice equally, and 40% of invoices are small Subscription debit orders paid in about 4 days that make up only 30% of invoiced value. The large Wholesale invoices, where the money is, pay slowest. The simple average therefore makes the debtors book look about 7 days healthier than the cash view and understates the deterioration (+16.4 days against +18.3). The weighted figure answers the question the Financial Director is asking: how long are our rands waiting. It belongs in the pack; the simple average should only appear beside it as a per-invoice view.

**What I cannot conclude.** **Invoices raised from February 2025 cannot be read.** The ledger was extracted on 30 Jun 2025, so recent invoices only appear in a days-to-settle average if they have already been paid, and only the fast ones have. Left alone, the chart shows Wholesale falling from 88 days in January to 70 in April and 49 in May, which looks like a collections recovery and is not one: 3,498 invoices (R88.6m) are still open, including 1,250 of the 2,006 raised in June. On the report page the days-to-settle measures exclude invoices raised in the 150 days before the extract (the slowest invoice ever settled took 143 days), so the trend stops at January 2025 with a footnote, and the recent position is shown through the open balance and ageing instead. Two further limits: the data cannot say who authorised the January 2024 change or whether it was priced, and the customer master shows 60 days for all Wholesale accounts even for 2023, when the ledger charged 30, so terms should be taken from the ledger.

**Recommendation.** Confirm who approved the January 2024 terms change and what it was priced at. If it was not priced, the R34m is an unrecovered funding cost; if it is reversible, the ageing page lists the accounts to start with.

---

## Model note: relationships I would explain differently with more time

1. Days-to-settle trends are invoice-date cohorts. The settlement-date relationship is inactive, so "cash received in March" would need `USERELATIONSHIP` and is not on the report.
2. The customer master shows 60-day terms for all Wholesale accounts, but the ledger charged 30 until December 2023. I use the ledger's terms and would ask finance which is authoritative.
3. Rep Target multiplies the monthly figure by months in the filter and assumes every rep was employed throughout. True here (all hired before July 2023), but a new hire would need proration.
4. Many accounts exceed their credit limit (for example Halvane Retail Group, R10.7m open against R6.0m), which suggests limits are not enforced or not maintained.
