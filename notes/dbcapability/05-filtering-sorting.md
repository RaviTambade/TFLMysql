# **🌱 Transflower Mentor Session Notes**

# **Database Capability – 05: Filtering and Sorting**

**TAP | Database Engineering | SQL Querying | Design Before Development**

Hands-on SQL skill

## **1. Today's learning goal**

Imagine we are developing an online shopping application.

Our database contains thousands of:

- Customers
- Products
- Orders
- Payments
- Categories

The business team asks:

1. Show only paid orders.
2. Find products costing more than ₹500.
3. Display the most expensive products first.
4. Show the latest ten orders.
5. Find customers who have not provided a phone number.

Can we retrieve all records and manually search for the required information?

No. We need SQL filtering and sorting.

**Today's learning objective:** Shape a query result so it answers a specific business question.

## **2. Understand the business scenario**

Consider the following Products table.

| ProductId | ProductName | Category    | CurrentPrice |
| --------- | ----------- | ----------- | ------------ |
| 101       | Laptop      | Electronics | 55000        |
| 102       | Keyboard    | Accessories | 1200         |
| 103       | Mouse       | Accessories | 650          |
| 104       | Monitor     | Electronics | 15000        |
| 105       | Adapter     | Accessories | 450          |
| 106       | Mobile      | Electronics | 25000        |

Suppose the manager asks:

"Show products costing more than ₹1,000."

We don't need all the records. We need only matching records.

This is called filtering.

## **3. Filtering records using WHERE**

The `WHERE` clause specifies which rows should be included in the query result.

**Syntax:**

```sql
SELECT column1, column2
FROM table_name
WHERE condition;
```

Example:

```sql
SELECT ProductId, ProductName, CurrentPrice
FROM Products
WHERE CurrentPrice > 1000;
```

Expected result:

| ProductId | ProductName | CurrentPrice |
| --------- | ----------- | ------------ |
| 101       | Laptop      | 55000        |
| 102       | Keyboard    | 1200         |
| 104       | Monitor     | 15000        |
| 106       | Mobile      | 25000        |

**Mentor explains:** SELECT chooses the columns. WHERE chooses the rows.

## **4. Comparison operators**

SQL provides comparison operators to build conditions.

| Operator | Meaning  | Example     |
| -------- | -------- | ----------- |
| `=`      | Equal to | Price = 500 |

\| `<>` | Not equal to | Status&#x20;

'PAID' |

| `>`  | Greater than          | Price > 1000  |
| ---- | --------------------- | ------------- |
| `>=` | Greater than or equal | Price >= 1000 |

\| `<=` | Less than or equal | Price = 1000;

````

Business question:

"Find all products costing ₹1,000 or more."

## 5. Combining conditions using AND and OR

Sometimes one condition is not sufficient.

Business requirement:

"Find products costing more than ₹500 and belonging to the Accessories category."

```sql
SELECT ProductId, ProductName, CurrentPrice
FROM Products
WHERE CurrentPrice > 500
AND Category = 'Accessories';
````

### **AND operator**

Both conditions must be true.

```plaintext
Condition A ---- TRUE
Condition B ---- TRUE
                  |
                  v
              Result TRUE
```

### **OR operator**

At least one condition must be true.

```sql
SELECT *
FROM Products
WHERE Category = 'Electronics'
OR Category = 'Accessories';
```

### **Combining AND and OR**

Use parentheses to make the intended logic explicit.

```sql
SELECT *
FROM Products
WHERE
    (Category = 'Electronics'
     AND CurrentPrice > 20000)
    OR
    (Category = 'Accessories'
     AND CurrentPrice < 1000);
```

**Mentor tip:** Parentheses make complex business rules easier to understand and maintain.

## **6. Pattern matching using LIKE**

Suppose the business asks:

"Find all products whose names start with A."

We can use `LIKE`.

```sql
SELECT *
FROM Products
WHERE ProductName LIKE 'A%';
```

Two important wildcard characters:

| Wildcard | Meaning                                               |
| -------- | ----------------------------------------------------- |
| `%`      | Any sequence of characters, including zero characters |
| `_`      | Exactly one character                                 |

Examples:

```sql
-- Names starting with A
SELECT *
FROM Products
WHERE ProductName LIKE 'A%';

-- Names ending with e
SELECT *
FROM Products
WHERE ProductName LIKE '%e';

-- Names containing "top"
SELECT *
FROM Products
WHERE ProductName LIKE '%top%';

-- Names with exactly four characters
SELECT *
FROM Products
WHERE ProductName LIKE '____';
```

Note: Case sensitivity depends on the database collation and comparison rules.

## **7. Filtering using BETWEEN, IN and NOT IN**

### **BETWEEN**

Find products within a price range.

```sql
SELECT *
FROM Products
WHERE CurrentPrice BETWEEN 500 AND 5000;
```

`BETWEEN` includes both boundaries.

### **IN**

Find products belonging to selected categories.

```sql
SELECT *
FROM Products
WHERE Category IN (
    'Electronics',
    'Accessories'
);
```

### **NOT IN**

Exclude selected categories.

```sql
SELECT *
FROM Products
WHERE Category NOT IN (
    'Electronics'
);
```

Be careful when using `NOT IN` with a list containing NULL, because SQL's three-valued logic can produce unexpected results.

## **8. Understanding NULL**

Imagine a customer has not provided a mobile number.

What value should we store?

NULL represents missing or unknown information.

It is not the same as:

- Zero
- Empty string
- A blank space

Consider:

```sql
SELECT *
FROM Customers
WHERE PhoneNumber IS NULL;
```

To find customers who have provided a phone number:

````sql
SELECT *
FROM Customers
WHERE PhoneNumber IS NOT NULL;
```DIL0

## 9. Sorting records using ORDER BY

Filtering answers:

"Which records do we need?"

Sorting answers:

"In what order should we display them?"

Example:

```sql
SELECT ProductName, CurrentPrice
FROM Products
ORDER BY CurrentPrice DESC;
````

Two sorting directions:

| Keyword | Meaning          |
| ------- | ---------------- |
| ASC     | Ascending order  |
| DESC    | Descending order |

Example ascending:

```sql
SELECT *
FROM Products
ORDER BY CurrentPrice ASC;
```

Example descending:

```sql
SELECT *
FROM Products
ORDER BY CurrentPrice DESC;
```

### **Sorting using multiple columns**

```sql
SELECT *
FROM Products
ORDER BY Category ASC,
         CurrentPrice DESC;
```

First, products are grouped in alphabetical category order. Within each category, the most expensive products appear first.

**Mentor tip:** If rows can have equal sort values, include a unique tie-breaker for deterministic ordering.

```sql
SELECT *
FROM Products
ORDER BY CurrentPrice DESC,
         ProductId ASC;
```

## **10. Limiting records using LIMIT**

Imagine the manager asks:

"Show the five most expensive products."

```sql
SELECT ProductId, ProductName, CurrentPrice
FROM Products
ORDER BY CurrentPrice DESC, ProductId ASC
LIMIT 5;
```

`LIMIT` restricts the number of returned rows.

Example:

```sql
SELECT *
FROM Products
LIMIT 10;
```

This returns up to ten rows, but without `ORDER BY`, the selected subset is not guaranteed to be in a meaningful or predictable order.

### **Pagination using LIMIT and OFFSET**

Suppose we want to display ten products per page.

```sql
-- Page 1
SELECT *
FROM Products
ORDER BY ProductId
LIMIT 10 OFFSET 0;
```

```sql
-- Page 2
SELECT *
FROM Products
ORDER BY ProductId
LIMIT 10 OFFSET 10;
```

```sql
-- Page 3
SELECT *
FROM Products
ORDER BY ProductId
LIMIT 10 OFFSET 20;
```

This is commonly used when building React product-list pages.

For very large datasets, keyset pagination can be more efficient than large OFFSET values.

## **11. Removing duplicates using DISTINCT**

Suppose the Orders table contains:

| OrderId | CustomerId | Status    |
| ------- | ---------- | --------- |
| 1       | 101        | PAID      |
| 2       | 102        | PENDING   |
| 3       | 103        | PAID      |
| 4       | 104        | CANCELLED |
| 5       | 105        | PENDING   |

The manager asks:

"Which order statuses are currently present?"

```sql
SELECT DISTINCT Status
FROM Orders
ORDER BY Status;
```

Expected result:

| Status    |
| --------- |
| CANCELLED |
| PAID      |
| PENDING   |

`DISTINCT` removes duplicate combinations from the selected columns.

## **12. Date filtering – Real business scenario**

Suppose the manager asks:

"Find all orders placed during December 2026."

Assume `OrderedAt` is a DATETIME column.

```sql
SELECT OrderId, CustomerId, OrderedAt, Status
FROM Orders
WHERE OrderedAt >= '2026-12-01'
AND OrderedAt < '2027-01-01'
ORDER BY OrderedAt DESC, OrderId DESC;
```

Why use an exclusive upper boundary?

Because the condition includes every timestamp on December 31, including fractional seconds, without needing to guess the last possible time of the day.

**Date range visualization**

Included

Excluded

Dec 1

Dec 31

Jan 1

Start is inclusive; end is exclusive.

## **13. Full-stack connection – E-commerce application**

How does filtering and sorting help our React application?

Imagine a customer opens the product catalogue and selects:

- Category: Electronics
- Minimum price: ₹10,000
- Sort: Price high to low
- Page: 1

The application flow:

```plaintext
              React Frontend
                    |
             Product Filters
                    |
                    v
              Product API
                    |
                    v
          ProductsController
                    |
                    v
           ProductService
                    |
                    v
         ProductRepository
                    |
                    v
              MySQL DB
                    |
                    v
        WHERE + ORDER BY
                    |
                    v
               LIMIT
                    |
                    v
            Filtered Products
                    |
                    v
              React UI
```

Example API request:

```http
GET /api/products?category=Electronics&minPrice=10000&sort=priceDesc&page=1&pageSize=10
```

The ASP.NET Core backend should validate the parameters and construct a parameterized query. Never directly concatenate untrusted user input into SQL.

## **14. TAP hands-on lab**

Practical assignment

**Problem statement: Build a Product Search and Order Filtering module.**

Use an E-commerce database containing:

- Products
- Customers
- Orders

Implement the following business queries.

| No. | Business requirement                    | SQL capability   |
| --- | --------------------------------------- | ---------------- |
| 1   | Products costing more than ₹5,000       | WHERE            |
| 2   | Products in Electronics category        | WHERE            |
| 3   | Products priced between ₹500 and ₹5,000 | BETWEEN          |
| 4   | Product names starting with A           | LIKE             |
| 5   | Products in selected categories         | IN               |
| 6   | Orders with PAID status                 | WHERE            |
| 7   | Orders not yet paid                     | NOT              |
| 8   | Customers without phone numbers         | IS NULL          |
| 9   | Five most expensive products            | ORDER BY + LIMIT |
| 10  | Latest ten orders                       | ORDER BY + LIMIT |
| 11  | Distinct order statuses                 | DISTINCT         |
| 12  | Orders within a date range              | Date filtering   |

**Expected evidence:**

- SQL scripts.
- Sample database records.
- Query output screenshots.
- Explanation of filtering conditions.
- A simple React product-filter interface connected to the API.

## **15. Assessment rubric**

| Assessment area                | Marks   |
| ------------------------------ | ------- |
| WHERE and comparison operators | 15      |
| AND, OR and parentheses        | 15      |
| LIKE, BETWEEN and IN           | 15      |
| NULL handling                  | 10      |
| ORDER BY                       | 15      |
| LIMIT and pagination           | 10      |
| DISTINCT                       | 5       |
| Date filtering                 | 5       |
| Business query implementation  | 10      |
| **Total**                      | **100** |

## **16. Knowledge check**

**TAP SQL Quiz**

0/5 answered

**1. Which SQL clause filters records?**

ORDER BY

WHERE

GROUP BY

LIMIT



**2. Which operator finds names beginning with A?**

LIKE '%A'

LIKE '\_A'

LIKE 'A%'

LIKE '%A%'



**3. How do you find rows where PhoneNumber is missing?**

PhoneNumber = NULL

PhoneNumber IS NULL

PhoneNumber == NULL

PhoneNumber NOT NULL



**4. Which clause sorts products from highest price to lowest?**

ORDER BY Price ASC

ORDER BY Price DESC

GROUP BY Price

LIMIT Price



**5. What should accompany LIMIT when you need the latest ten orders?**

DISTINCT

ORDER BY OrderedAt DESC

GROUP BY

CHECK



Check my answers

## **17. Mentor's closing thought**

A database contains information.

SQL helps us ask meaningful questions about that information.

- WHERE answers: Which rows?
- ORDER BY answers: In what order?
- LIMIT answers: How many?
- DISTINCT answers: Which unique values?

> A good developer does not retrieve all the data and search manually. A good developer teaches the database exactly what information is required.

**Next learning milestone:** SQL Aggregation and Grouping – COUNT, SUM, AVG, MIN, MAX, GROUP BY and HAVING.

*Business question: How many orders has each customer placed, and which customers have spent the most money?*