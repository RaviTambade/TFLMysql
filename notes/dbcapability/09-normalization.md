# **Database Capability – 10**

## **Database Normalization: 1NF, 2NF, 3NF and Denormalization**

**TAP | Database Engineering | Data Modeling | Design Before Development | Mentor: Ravi Sir**

### **1. Mentor's goal**

Help students understand how to organize database tables so that business facts are stored consistently, duplication is minimized, and data modifications become predictable.

Imagine an e-commerce application. A customer places five orders. Every order contains multiple products. Should we store the customer's name and email repeatedly in every order item?

What happens if the customer changes their email address?

What happens if we update four records but forget the fifth?

This is a database design problem.

The solution is **Database Normalization**.

### **2. Start with a business story**

Imagine Transflower is developing an online shopping application.

Initially, a developer creates one large table to store everything.

**Poorly designed OrderDetails table**

| OrderId | CustomerName | Email           | Product  |
| ------- | ------------ | --------------- | -------- |
| 101     | Amit         | amit\@mail.com  | Laptop   |
| 101     | Amit         | amit\@mail.com  | Mouse    |
| 102     | Sneha        | sneha\@mail.com | Keyboard |
| 103     | Amit         | amit\@mail.com  | Monitor  |
| 104     | Rahul        | rahul\@mail.com | Laptop   |

Design problem

- Customer information is repeated.
- Product information may be repeated.
- Updating customer details requires multiple changes.
- Deleting an order may accidentally remove important information.

**Mentor asks:** What if Amit changes his email address?

**Student:** We must update every record containing Amit's email.

**Mentor:** Correct. What happens if we miss one record?

**Student:** The database contains conflicting customer information.

**Mentor:** Exactly. Good database design should prevent this situation.

### **3. What is database normalization?**

Normalization is the process of organizing relational database tables to reduce unnecessary duplication and prevent data anomalies.

Think of a library.

- One register stores book information.
- Another register stores member information.
- Another register stores book issue transactions.

Why not maintain everything in one register?

Because each fact belongs to a particular business entity.

Normalization organizes information according to what it describes.

**Normalization journey**

**Unnormalized table**

Repeated and mixed business facts

**1NF – First Normal Form**

Atomic values, no repeating groups

**2NF – Second Normal Form**

No partial dependency on a composite candidate key

**3NF – Third Normal Form**

No inappropriate transitive dependency of non-key attributes

### **4. Understand database anomalies**

Before learning normal forms, understand three problems caused by poor database design.

**A. Update anomaly**

Amit changes his email address.

If his email appears in five rows, all five rows must be updated.

Missing one row creates inconsistent information.

**B. Insert anomaly**

Suppose we want to register a new customer, but the customer has not placed an order.

If our table requires order information, we may be unable to store the customer independently.

**C. Delete anomaly**

Suppose Rahul has placed only one order.

If we delete that order record, we may accidentally lose Rahul's customer information too.

These are called database anomalies.

### **5. First Normal Form (1NF)**

**Rule:** Every column should contain one atomic value for each row, with no repeating groups.

Consider this poorly designed table:

| OrderId | CustomerName | Products          |
| ------- | ------------ | ----------------- |
| 101     | Amit         | Laptop, Mouse     |
| 102     | Sneha        | Keyboard, Monitor |

The `Products` column contains multiple values.

This makes searching, filtering and updating difficult.

For example:

- Find all orders containing Mouse.
- Update the price of Laptop.
- Count the number of products in each order.

We should represent each order item as a separate row.

**Convert into 1NF:**

| OrderId | CustomerName | Product  |
| ------- | ------------ | -------- |
| 101     | Amit         | Laptop   |
| 101     | Amit         | Mouse    |
| 102     | Sneha        | Keyboard |
| 102     | Sneha        | Monitor  |

Now each cell contains a single value.

**SQL design:**

```sql
CREATE TABLE OrderItems (
    OrderId INT NOT NULL,
    ProductId INT NOT NULL,
    Quantity INT NOT NULL
);
```

**Mentor explanation:** One row should represent one occurrence of the relationship being recorded.

### **6. Second Normal Form (2NF)**

**Rule:**

- The table must already satisfy 1NF.
- Every non-key attribute must depend on the whole of every candidate key, not just a proper subset of a composite candidate key.

Let's understand with an example.

Suppose we have a StudentCourse table:

| StudentId | CourseId | StudentName | CourseName | Grade |
| --------- | -------- | ----------- | ---------- | ----- |
| 1         | 101      | Amit        | C#         | A     |
| 1         | 102      | Amit        | React      | B     |
| 2         | 101      | Sneha       | C#         | A     |
| 3         | 103      | Rahul       | Python     | A     |

Assume `(StudentId, CourseId)` is the candidate key.

Now examine the dependencies:

- StudentId determines StudentName.
- CourseId determines CourseName.
- StudentId + CourseId determines Grade.

**Composite key dependency**

**StudentId + CourseId**

Composite candidate key

**Grade**

Depends on the whole key

**Partial dependencies**

**StudentId**

StudentName

**CourseId**

CourseName

StudentName depends only on StudentId.

CourseName depends only on CourseId.

These are partial dependencies.

To achieve 2NF, split the table into three tables.

**Students**

| StudentId | StudentName |
| --------- | ----------- |
| 1         | Amit        |
| 2         | Sneha       |
| 3         | Rahul       |

**Courses**

| CourseId | CourseName |
| -------- | ---------- |
| 101      | C#         |
| 102      | React      |
| 103      | Python     |

**StudentCourses**

| StudentId | CourseId | Grade |
| --------- | -------- | ----- |
| 1         | 101      | A     |
| 1         | 102      | B     |
| 2         | 101      | A     |
| 3         | 103      | A     |

Now student and course facts are stored in their own tables.

The grade depends on the student-course combination.

### **7. Third Normal Form (3NF)**

**Rule:**

- The table must satisfy 2NF.
- Non-key attributes must not depend transitively on a candidate key.

Let's consider a customer table.

| CustomerId | CustomerName | PostalCode | City   |
| ---------- | ------------ | ---------- | ------ |
| 1          | Amit         | 411001     | Pune   |
| 2          | Sneha        | 411001     | Pune   |
| 3          | Rahul        | 400001     | Mumbai |

Assume the business rule says each postal code determines one city.

Then:

```plaintext
CustomerId
    |
    v
PostalCode
    |
    v
City
```

City is a fact about the postal code, not directly an independent fact about each customer.

This creates a transitive dependency:

`CustomerId → PostalCode → City`

We can split the design.

**Customers**

| CustomerId | CustomerName | PostalCode |
| ---------- | ------------ | ---------- |
| 1          | Amit         | 411001     |
| 2          | Sneha        | 411001     |
| 3          | Rahul        | 400001     |

**PostalCodes**

| PostalCode | City   |
| ---------- | ------ |
| 411001     | Pune   |
| 400001     | Mumbai |

SQL implementation:

```sql
CREATE TABLE PostalCodes (
    PostalCode VARCHAR(10) PRIMARY KEY,
    City VARCHAR(100) NOT NULL
);

CREATE TABLE Customers (
    CustomerId INT PRIMARY KEY,
    CustomerName VARCHAR(100) NOT NULL,
    PostalCode VARCHAR(10),
    FOREIGN KEY (PostalCode)
        REFERENCES PostalCodes(PostalCode)
);
```

**Important design assumption:** A postal code determining a city is a simplified business rule. Real postal geography can be more complex, and a production system may need a richer location model.

### **8. Practical e-commerce normalized schema**

Let's now design a proper database for Transflower's e-commerce application.

**Customers**

Customer identity and contact details

`CustomerId (PK)`, `FullName`, `Email`

**Orders**

Customer purchase transactions

`OrderId (PK)`, `CustomerId (FK)`, `OrderedAt`, `Status`

**Products**

Product catalogue

`ProductId (PK)`, `ProductName`, `CurrentPrice`

**OrderItems**

Products and quantities in each order

`OrderId (PK, FK)`, `ProductId (PK, FK)`, `Quantity`, `UnitPrice`

Relational structure:

```plaintext
              CUSTOMERS
             ------------
             CustomerId PK
             FullName
             Email
                  |
                  | 1
                  |
                  | N
                ORDERS
             ------------
             OrderId PK
             CustomerId FK
             OrderedAt
             Status
                  |
                  | 1
                  |
                  | N
              ORDER_ITEMS
             ------------
             OrderId PK, FK
             ProductId PK, FK
             Quantity
             UnitPrice
                  |
                  | N
                  |
                  | 1
               PRODUCTS
             ------------
             ProductId PK
             ProductName
             CurrentPrice
```

Why do we store `UnitPrice` in OrderItems?

Imagine Amit purchased a laptop for ₹55,000.

Six months later, the current laptop price changes to ₹60,000.

Should the old order suddenly show ₹60,000?

No.

`UnitPrice` represents the historical price agreed at purchase time. It is a meaningful transaction snapshot, not unnecessary duplication.

**Mentor lesson:** Normalization does not mean removing every repeated value. It means storing facts in the correct place according to their meaning and dependencies.

### **9. Denormalization – When duplication is intentional**

So far, we have learned to reduce duplication.

But real-world systems sometimes introduce carefully selected redundant data to improve performance.

This is called denormalization.

Example: An e-commerce dashboard frequently displays total order value per customer.

Instead of calculating it from thousands of order items every time, the application may maintain a summary table.

```sql
CREATE TABLE CustomerSummary (
    CustomerId INT PRIMARY KEY,
    TotalOrders INT NOT NULL DEFAULT 0,
    TotalSpend DECIMAL(12,2) NOT NULL DEFAULT 0
);
```

This can improve report response time when the workload justifies it.

But there is a responsibility.

Whenever an order is created, cancelled, refunded or modified, the summary must remain correct.

**Normalized design**

Data consistency first

Calculate the report from authoritative transactional tables.

**Denormalized design**

Performance with responsibility

Maintain a summary or cache and ensure every write and recovery path keeps it synchronized.

**Rule:** Normalize first. Measure performance. Denormalize only when a demonstrated need justifies the additional consistency work.

### **10. Normalization in TFLCoMentor Attendance System**

Let's apply these concepts to our own product.

Suppose TFLCoMentor stores student, course, session and attendance details.

A poorly designed table might look like this:

| StudentName | CourseName | MentorName | SessionDate | Status  |
| ----------- | ---------- | ---------- | ----------- | ------- |
| Amit        | .NET       | Ravi       | 26-Dec      | Present |
| Amit        | .NET       | Ravi       | 27-Dec      | Late    |
| Sneha       | .NET       | Ravi       | 26-Dec      | Present |

What problems can arise?

- Mentor details are repeated.
- Course details are repeated.
- Student details are repeated.
- A mentor name change requires many updates.
- Deleting attendance may remove the only copy of some facts.

A normalized design:

```plaintext
STUDENTS
   |
   | 1:N
   v
ATTENDANCE
   ^
   | N:1
   |
SESSIONS
   |
   +---- COURSES
   |
   +---- MENTORS
```

Suggested tables:

**Students**

```sql
CREATE TABLE Students (
    StudentId INT PRIMARY KEY AUTO_INCREMENT,
    FullName VARCHAR(100) NOT NULL,
    Email VARCHAR(150) UNIQUE NOT NULL
);
```

**Courses**

```sql
CREATE TABLE Courses (
    CourseId INT PRIMARY KEY AUTO_INCREMENT,
    CourseName VARCHAR(100) NOT NULL
);
```

**Mentors**

```sql
CREATE TABLE Mentors (
    MentorId INT PRIMARY KEY AUTO_INCREMENT,
    MentorName VARCHAR(100) NOT NULL,
    Email VARCHAR(150) UNIQUE NOT NULL
);
```

**Sessions**

```sql
CREATE TABLE Sessions (
    SessionId INT PRIMARY KEY AUTO_INCREMENT,
    CourseId INT NOT NULL,
    MentorId INT NOT NULL,
    SessionDate DATE NOT NULL,
    Topic VARCHAR(150),

    FOREIGN KEY (CourseId)
        REFERENCES Courses(CourseId),

    FOREIGN KEY (MentorId)
        REFERENCES Mentors(MentorId)
);
```

**Attendance**

```sql
CREATE TABLE Attendance (
    AttendanceId INT PRIMARY KEY AUTO_INCREMENT,
    StudentId INT NOT NULL,
    SessionId INT NOT NULL,
    Status VARCHAR(20) NOT NULL,

    FOREIGN KEY (StudentId)
        REFERENCES Students(StudentId),

    FOREIGN KEY (SessionId)
        REFERENCES Sessions(SessionId),

    UNIQUE (StudentId, SessionId)
);
```

Notice that we have separated student, mentor, course, session and attendance facts.

This is the foundation of a maintainable application database.

### **11. How normalization helps full-stack developers**

A React developer may see a student attendance dashboard.

But behind that screen, the database must maintain reliable facts.

```plaintext
React UI
   |
   v
ASP.NET Core Web API
   |
   v
AttendanceService
   |
   v
AttendanceRepository
   |
   v
MySQL Database
   |
   +---- Students
   |
   +---- Courses
   |
   +---- Mentors
   |
   +---- Sessions
   |
   +---- Attendance
```

The repository can use JOINs to generate reports.

The service can enforce business rules.

The database constraints protect relationships and data integrity.

**Engineering principle:** Good UI cannot compensate for poor data modeling.

### **12. TAP hands-on assignment**



Practical Lab

**Normalize a Student Course Management Database**



Given this table:

| StudentId | CourseId | StudentName | CourseName | MentorName | Grade |
| --------- | -------- | ----------- | ---------- | ---------- | ----- |
| 1         | 101      | Amit        | C#         | Ravi       | A     |
| 1         | 102      | Amit        | React      | Sneha      | B     |
| 2         | 101      | Rahul       | C#         | Ravi       | A     |
| 3         | 103      | Priya       | Python     | Amit       | A     |

Assume:

- `(StudentId, CourseId)` is the candidate key.
- StudentId determines StudentName.
- CourseId determines CourseName and MentorId.
- MentorId determines MentorName.
- Grade depends on the student-course combination.

**Student tasks:**

1. Identify the candidate key.
2. Identify partial dependencies.
3. Convert the design into 1NF.
4. Convert the design into 2NF.
5. Identify transitive dependencies.
6. Convert the design into 3NF.
7. Draw the final ER diagram.
8. Create MySQL tables with primary and foreign keys.
9. Insert sample records.
10. Write JOIN queries to reconstruct the original report.

**Expected tables:**

- Students
- Courses
- Mentors
- StudentCourses

### **13. Knowledge check**

**TAP Database Assessment**

0/6 answered

**1. What is the primary goal of normalization?**

Increase duplication

Reduce anomalies and unnecessary duplication

Remove all foreign keys

**2. Which normal form requires atomic values and no repeating groups?**

1NF

2NF

3NF

**3. What is a partial dependency?**

A non-key attribute depends on part of a composite candidate key

A table has no primary key

A foreign key references another database

**4. Which normal form addresses transitive dependencies?**

1NF

2NF

3NF

**5. Why store UnitPrice in OrderItems?**

To duplicate product data unnecessarily

To preserve the historical transaction price

To avoid using a primary key

**6. When should a developer consider denormalization?**

Before understanding the data

Whenever there are multiple tables

After measuring a performance need and planning consistency

Submit answers

### **14. Mentor's closing thought**

> A database is not just a place to store information. It is a model of how a business works.

When students learn normalization, they learn to identify business entities, understand dependencies, separate responsibilities and protect facts from conflicting updates.

**Design the data correctly before writing application code.**


**Learn Data Modeling. Protect Business Facts. Build Reliable Software.**