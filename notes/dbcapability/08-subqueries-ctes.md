# **Database Capability – 08**

## **SQL Subqueries and Common Table Expressions (CTEs)**

**TAP | Database Engineering | Advanced SQL | Mentor: Ravi Sir**

### **1. Mentor's goal**

Teach students how to break complex business questions into smaller, readable SQL query steps.

So far, we have learned:

- SELECT – Retrieve records.
- WHERE – Filter records.
- GROUP BY – Group records.
- JOIN – Combine related tables.
- Aggregate functions – Summarize records.

Now imagine a business owner asks:

- Find customers who have placed paid orders.
- Find customers who have never purchased anything.
- Find customers whose total spending is greater than ₹10,000.
- Find products whose price is greater than the average product price.

These questions require more than a simple SELECT statement.

We need **Subqueries and CTEs**.

### **2. Start with a business story**

Imagine Transflower is developing an e-commerce application.

The application maintains three important tables:

- Customers
- Orders
- OrderItems

**Customers**

| CustomerId | FullName |
| ---------- | -------- |
| 1          | Amit     |
| 2          | Sneha    |
| 3          | Rahul    |
| 4          | Priya    |

**Orders**

| OrderId | CustomerId | Status    |
| ------- | ---------- | --------- |
| 101     | 1          | PAID      |
| 102     | 2          | PENDING   |
| 103     | 1          | PAID      |
| 104     | 3          | CANCELLED |

**OrderItems**

| OrderId | Product  | Quantity | UnitPrice |
| ------- | -------- | -------- | --------- |
| 101     | Laptop   | 1        | 55000     |
| 101     | Mouse    | 2        | 800       |
| 102     | Keyboard | 1        | 1500      |
| 103     | Monitor  | 1        | 12000     |

Management asks:

"Show me customers who have successfully purchased something."

Amit has paid orders. Sneha has only a pending order. Rahul has a cancelled order. Priya has no order.

How can SQL answer this question?

### **3. What is a subquery?**

A subquery is a SQL query written inside another SQL statement.

Think of it as asking a smaller question to answer a bigger question.

**Business question: Find customers who have paid orders.**

First, ask the smaller question:

"Which customers have paid orders?"

```sql
SELECT customer_id
FROM orders
WHERE status = 'PAID';
```

Result:

| customer_id |
| ----------- |
| 1           |
| 1           |

Now use this result to answer the main question.

```sql
SELECT
    customer_id,
    full_name
FROM customers
WHERE customer_id IN (
    SELECT customer_id
    FROM orders
    WHERE status = 'PAID'
);
```

Expected result:

| customer_id | full_name |
| ----------- | --------- |
| 1           | Amit      |

Notice that Amit appears only once in the outer query, even though he has two paid orders.

**Mentor observation:** A subquery allows us to use the result of one query inside another query.

### **4. IN operator with subqueries**

`IN` checks whether a value belongs to a set of values.

Example: Find products belonging to categories that are active.

```sql
SELECT
    product_id,
    product_name
FROM products
WHERE category_id IN (
    SELECT category_id
    FROM categories
    WHERE is_active = TRUE
);
```

Execution concept:

**Step 1 – Inner query**

Find active category IDs.

**101, 102, 104**

**Step 2 – Outer query**

Find products whose CategoryId matches one of those values.

**Final result**

Active-category products.

### **5. EXISTS operator**

Sometimes we don't need the actual values from another table.

We only need to know whether a related record exists.

**Business question:** Find customers who have at least one paid order.

```sql
SELECT
    c.customer_id,
    c.full_name
FROM customers AS c
WHERE EXISTS (
    SELECT 1
    FROM orders AS o
    WHERE o.customer_id = c.customer_id
      AND o.status = 'PAID'
);
```

What does `SELECT 1` mean?

It simply communicates that we are interested in the existence of a matching row, not its column values.

`EXISTS` returns TRUE if the subquery produces at least one row.

**Mentor analogy:** Imagine checking whether a student has submitted at least one assignment. You don't need to count every assignment or retrieve all assignment details. You only need to know whether a submission exists.

### **6. Correlated subqueries**

Now let's understand an important concept.

A correlated subquery refers to a column from the outer query.

Consider:

```sql
SELECT
    c.customer_id,
    c.full_name
FROM customers AS c
WHERE EXISTS (
    SELECT 1
    FROM orders AS o
    WHERE o.customer_id = c.customer_id
);
```

Observe:

```sql
o.customer_id = c.customer_id
```

`c.customer_id` belongs to the outer query.

The inner query depends on the current customer being considered.

This is called a correlated subquery.

**Conceptual execution**

Outer query: Consider a customer.

Inner query: Check whether this customer has an order.

Return the customer if a matching order exists.

Conceptually, this is evaluated for each outer row. However, the database optimizer may transform the query, so do not assume that the inner query physically executes once per customer.

### **7. NOT EXISTS – Find records without relationships**

This is an especially useful business query.

**Business question:** Find customers who have never placed an order.

```sql
SELECT
    c.customer_id,
    c.full_name
FROM customers AS c
WHERE NOT EXISTS (
    SELECT 1
    FROM orders AS o
    WHERE o.customer_id = c.customer_id
);
```

Expected result:

| customer_id | full_name |
| ----------- | --------- |
| 4           | Priya     |

Why is Priya returned?

Because no matching order exists for customer ID 4.

**Another business example:** Find students who have not submitted any assignment.

```sql
SELECT
    s.student_id,
    s.full_name
FROM students AS s
WHERE NOT EXISTS (
    SELECT 1
    FROM submissions AS sub
    WHERE sub.student_id = s.student_id
);
```

This is useful for building a mentor's follow-up dashboard.

**Important:** Be cautious with `NOT IN`. If its subquery returns a NULL value, the comparison can evaluate to UNKNOWN and unexpectedly filter out rows. `NOT EXISTS` is often a safer expression for this business question.

### **8. Subqueries with aggregate functions**

Let's solve a different business problem.

**Business question:** Find products whose price is greater than the average product price.

First, calculate the average.

```sql
SELECT AVG(price)
FROM products;
```

Now use it inside another query.

```sql
SELECT
    product_id,
    product_name,
    price
FROM products
WHERE price > (
    SELECT AVG(price)
    FROM products
);
```

This is called a scalar subquery because the inner query returns one value.

Other useful examples:

**Find the most expensive product.**

```sql
SELECT *
FROM products
WHERE price = (
    SELECT MAX(price)
    FROM products
);
```

**Find orders whose total amount is greater than the average order amount.**

```sql
SELECT
    order_id,
    total_amount
FROM orders
WHERE total_amount > (
    SELECT AVG(total_amount)
    FROM orders
);
```

### **9. What is a CTE?**

CTE stands for **Common Table Expression**.

A CTE allows us to give a name to an intermediate query result.

Instead of writing a large nested query, we divide the problem into readable steps.

A CTE starts with the `WITH` keyword.

Consider this business requirement:

"Find customers whose total paid order value exceeds ₹1,00,000."

We need to:

1. Identify paid orders.
2. Calculate total spending per customer.
3. Find customers spending more than ₹1,00,000.
4. Display customer names.

We can express this using a CTE.

```sql
WITH customer_totals AS (
    SELECT
        o.customer_id,
        SUM(oi.quantity * oi.unit_price) AS total_spend
    FROM orders AS o
    JOIN order_items AS oi
        ON oi.order_id = o.order_id
    WHERE o.status = 'PAID'
    GROUP BY o.customer_id
)
SELECT
    c.customer_id,
    c.full_name,
    ct.total_spend
FROM customer_totals AS ct
JOIN customers AS c
    ON c.customer_id = ct.customer_id
WHERE ct.total_spend > 100000;
```

Notice the structure:

**CTE: customer_totals**

Join Orders and OrderItems.

Filter paid orders.

Calculate total spending per customer.

**Main query**

Join customer totals with Customers.

Filter spending above ₹1,00,000.

**Final customer spending report**

**Mentor observation:** A CTE makes complex SQL easier to read, explain, debug and maintain.

### **10. Multiple CTEs**

We can define multiple named query results in the same `WITH` clause.

Example: Calculate customer spending and then classify customers.

```sql
WITH customer_totals AS (
    SELECT
        customer_id,
        SUM(total_amount) AS total_spend
    FROM orders
    WHERE status = 'PAID'
    GROUP BY customer_id
),
customer_categories AS (
    SELECT
        customer_id,
        total_spend,
        CASE
            WHEN total_spend >= 100000 THEN 'Premium'
            WHEN total_spend >= 50000 THEN 'Regular'
            ELSE 'Standard'
        END AS customer_type
    FROM customer_totals
)
SELECT *
FROM customer_categories
ORDER BY total_spend DESC;
```

Here:

- `customer_totals` calculates spending.
- `customer_categories` classifies customers.
- The final query produces the report.

Each CTE can refer to an earlier CTE in the same WITH clause.

### **11. Recursive CTEs – Understanding hierarchy**

MySQL also supports recursive CTEs.

Imagine an employee hierarchy:

```plaintext
CEO
 |
 +---- Engineering Manager
 |          |
 |          +---- Developer A
 |          |
 |          +---- Developer B
 |
 +---- HR Manager
            |
            +---- HR Executive
```

A recursive CTE can help traverse hierarchical data.

Example employee table:

```sql
CREATE TABLE Employees (
    EmployeeId INT PRIMARY KEY,
    EmployeeName VARCHAR(100),
    ManagerId INT NULL
);
```

Recursive query:

```sql
WITH RECURSIVE employee_hierarchy AS (
    SELECT
        EmployeeId,
        EmployeeName,
        ManagerId,
        1 AS Level
    FROM Employees
    WHERE ManagerId IS NULL

    UNION ALL

    SELECT
        e.EmployeeId,
        e.EmployeeName,
        e.ManagerId,
        eh.Level + 1
    FROM Employees AS e
    JOIN employee_hierarchy AS eh
        ON e.ManagerId = eh.EmployeeId
)
SELECT *
FROM employee_hierarchy
ORDER BY Level, EmployeeId;
```

The recursive CTE works in two parts:

1. Anchor query – Finds the starting employee, such as the CEO.
2. Recursive query – Finds employees reporting to the previously discovered employees.

This technique is useful for:

- Employee reporting structures.
- Product category hierarchies.
- Organizational structures.
- Parent-child relationships.
- Hierarchical menu systems.

### **12. Choosing the right SQL technique**

| Requirement                                   | Recommended technique |
| --------------------------------------------- | --------------------- |
| Check whether a matching row exists           | EXISTS                |
| Check whether a value belongs to a result set | IN                    |
| Find rows without a matching relationship     | NOT EXISTS            |
| Retrieve columns from related tables          | JOIN                  |
| Calculate a single value for comparison       | Scalar subquery       |
| Make complex queries readable                 | CTE                   |
| Traverse hierarchical data                    | Recursive CTE         |

**Important performance lesson:** CTEs are not automatically faster than subqueries. Their main advantage is query organization and readability. MySQL may merge or materialize CTEs depending on the query and optimizer decisions.

Use `EXPLAIN` and realistic data to investigate performance.

### **13. Full-stack application connection**

How can we use these concepts in TFLCoMentor?

Imagine a mentor opening the Student Progress Dashboard.

The mentor wants to identify:

- Students who haven't submitted assignments.
- Students who haven't attended recent sessions.
- Students with low assessment scores.
- Students who have completed all assignments.
- Students who need additional mentor support.

These questions require relationships and nested queries.

```plaintext
React Student Progress Dashboard
               |
               v
        ASP.NET Core API
               |
               v
       StudentProgressService
               |
               v
      StudentProgressRepository
               |
               v
            MySQL
               |
      +--------+--------+
      |        |        |
   Students  Sessions  Attendance
      |
   Assignments
      |
   Submissions
      |
   Assessments
      |
   Results
               |
               v
     Subqueries + CTEs
               |
               v
      Student Progress Report
```

Example: Find students who have not submitted any assignment.

```sql
SELECT
    s.StudentId,
    s.FullName
FROM Students AS s
WHERE NOT EXISTS (
    SELECT 1
    FROM Submissions AS sub
    WHERE sub.StudentId = s.StudentId
);
```

This query can become part of a mentor's intervention report.

### **14. TAP hands-on practical assignment**



Practical Lab

**Build an E-commerce Customer Intelligence Report**



Use the following tables:

- Customers
- Orders
- OrderItems
- Products
- Categories

Implement these business questions:

| No. | Business question                            | SQL capability        |
| --- | -------------------------------------------- | --------------------- |
| 1   | Find customers who have paid orders          | IN                    |
| 2   | Find customers with at least one order       | EXISTS                |
| 3   | Find customers without any order             | NOT EXISTS            |
| 4   | Find products priced above average           | Scalar subquery       |
| 5   | Find products with maximum price             | MAX + subquery        |
| 6   | Calculate spending per customer              | CTE + GROUP BY        |
| 7   | Find customers spending above ₹50,000        | CTE + WHERE           |
| 8   | Classify customers by spending               | Multiple CTEs + CASE  |
| 9   | Find students without assignment submissions | Correlated NOT EXISTS |
| 10  | Display an employee reporting hierarchy      | Recursive CTE         |

**Expected deliverables**

- MySQL database creation script.
- Sample records.
- Ten SQL queries.
- Output screenshots.
- Query explanations.
- Comparison of one subquery and one CTE solving the same business question.

### **15. Knowledge check**

**TAP SQL assessment**

0/5 answered

**1. What is a subquery?**

A query inside another SQL statement

A database index

A table constraint

**2. Which operator checks whether a related record exists?**

ORDER BY

EXISTS

DISTINCT

**3. What makes a subquery correlated?**

It uses GROUP BY

It references a column from the outer query

It always returns multiple rows

**4. Which keyword starts a CTE?**

WITH

CREATE

DECLARE

**5. Which CTE type supports hierarchical traversal?**

Scalar CTE

Recursive CTE

Temporary CTE

Submit answers

### **16. Mentor's closing thought**

> A good developer writes SQL queries. A good software engineer breaks business problems into smaller logical steps and connects those steps into a meaningful solution.

Subqueries teach us decomposition. CTEs teach us organization. Recursive CTEs teach us how to navigate relationships and hierarchies.

