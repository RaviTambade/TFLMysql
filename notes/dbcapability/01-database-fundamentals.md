# **🌱 Transflower Mentor Session Notes**

# **Database Capability – 01: Database Fundamentals**

TAP | Foundation Module | Database Engineering | Mentor: Ravi Sir

**Learning philosophy: Understand the business before designing the database.**

## **1. Mentor's opening story – Why do we need a database?**

Imagine Transflower is conducting a six-month TAP program with 40 students.

Every day, the mentor wants to know:

- How many students are enrolled?
- Who attended today's session?
- Which students are absent?
- Which courses are they learning?
- Which assignments have they completed?
- What is each student's progress?

Initially, someone might maintain Excel sheets.

But as the number of students, sessions, assessments and projects increases, managing information becomes difficult.

We need a systematic way to store, organize, relate, retrieve and protect business information.

**That is why we need a Database Management System (DBMS).**

[Data Modelling For Beginners - The Data School](https://images.openai.com/static-rsc-4/fvAbbHHCCbhE2Y5znmL1TGpgbQXNnmX_23KAVV5egBZxYki-i11m0cMkjA1dDxXXnskW1xu2ggwlWq23fY4CitrrjCZmN6iDHUqFEYw6Kyl40jUXS6r7xSlsnFNQUW3TUShR4GvzsmarCeVffnGUer3IfcsGDukJGgwsbWM9_mg?purpose=inline)

[thedataschool.co.uk](https://www.thedataschool.co.uk/rosh-khan/data-modelling-for-beginners/?utm_source=chatgpt.com)

A database is not merely a collection of files. It is a structured environment for managing business facts and relationships.

## **2. Understand the database vocabulary**

Let's use an e-commerce application as our classroom example.

| Concept     | Meaning                       | Business example     |
| ----------- | ----------------------------- | -------------------- |
| Database    | Organized collection of data  | OnlineShop           |
| Schema      | Logical container for objects | dbo / shop           |
| Table       | Collection of related records | Customers            |
| Row         | One individual record         | Asha Rao             |
| Column      | One property                  | Email                |
| Data type   | Defines the kind of value     | VARCHAR              |
| Primary Key | Unique row identifier         | CustomerId           |
| Foreign Key | Reference to another table    | CustomerId in Orders |

### **Think like a software engineer**

A customer is a business entity.

A customer has properties:

```plaintext
Customer
   |
   +---- CustomerId
   +---- FullName
   +---- Email
   +---- MobileNumber
   +---- CreatedAt
```

We translate this business understanding into a database table.

## **3. How does a relational database organize information?**

Consider an online shopping application.

**Business entities and their relationships**

**CUSTOMERS**

CustomerId (PK)

FullName

Email

One customer can place many orders

**ORDERS**

OrderId (PK)

CustomerId (FK)

OrderDate

TotalAmount

One order can contain many items

**ORDER_ITEMS**

OrderItemId (PK)

OrderId (FK)

ProductId (FK)

Quantity

UnitPrice

**PRODUCTS**

ProductId (PK)

ProductName

Price

**Mentor explains:**

Why don't we store customer names repeatedly in every order?

Because relational database design helps us avoid unnecessary duplication and maintain consistency.

The database uses keys to connect related records.

## **4. Understanding database data types**

A database column must have an appropriate data type.

| Data type     | Purpose              | Example      |
| ------------- | -------------------- | ------------ |
| INT           | Whole numbers        | CustomerId   |
| VARCHAR(120)  | Variable-length text | FullName     |
| DECIMAL(10,2) | Exact decimal values | ProductPrice |
| DATE          | Calendar date        | BirthDate    |
| DATETIME      | Date and time        | CreatedAt    |
| BOOLEAN       | True / False         | IsActive     |

### **Mentor's practical analogy**

Think about a phone number.

Should we store it as an integer?

No!

A phone number is an identifier, not a mathematical quantity.

For example:

```plaintext
+91 09876543210
```

If we store it as a numeric value, we can lose leading zeroes and formatting information.

Therefore, store phone numbers as text.

**Engineering principle: Choose data types according to business meaning, not merely according to appearance.**

## **5. Hands-on Lab – Create your first database**

We will use MySQL for this demonstration.

Practical exercise 01

**Step 1 – Create a database**

```sql
CREATE DATABASE shop;

USE shop;
```

**Step 2 – Create a Customers table**

```sql
CREATE TABLE customers
(
    customer_id INT PRIMARY KEY AUTO_INCREMENT,

    full_name VARCHAR(120) NOT NULL,

    email VARCHAR(255) NOT NULL UNIQUE,

    created_at DATETIME
        NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

**Step 3 – Insert customer records**

```sql
INSERT INTO customers
(full_name, email)
VALUES
('Asha Rao', 'asha@example.test'),
('Rahul Patil', 'rahul@example.test'),
('Sneha Kulkarni', 'sneha@example.test');
```

**Step 4 – Retrieve customer records**

```sql
SELECT * FROM customers;
```

Expected output:

| customer_id | full_name      | email               |
| ----------- | -------------- | ------------------- |
| 1           | Asha Rao       | asha\@example.test  |
| 2           | Rahul Patil    | rahul\@example.test |
| 3           | Sneha Kulkarni | sneha\@example.test |

**Step 5 – Understand table structure**

```sql
DESCRIBE customers;
```

The database now knows the structure and constraints of our customer information.

## **6. Connect database concepts with application development**

As software engineers, students should understand how application code interacts with the database.

## **Full-stack data flow**

**React Component**

Customer Registration Form

**ASP.NET Core Web API**

CustomersController

**Service Layer**

CustomerService

**Repository Layer**

CustomerRepository

**MySQL Database**

shop → customers table

The application sends a request, the backend processes it, and the repository communicates with the database.

This is how business information travels through a modern application.

## **7. TAP Student Practical Assignment**

**Problem statement: Design a Student Management Database.**

Transflower wants to maintain student information for its TAP program.

Create a database called `TAPDatabase`.

Design these tables:

1. Students
2. Courses
3. Mentors
4. Enrollments

Your assignment:

- Identify the columns for each table.
- Select appropriate data types.
- Identify primary keys.
- Identify foreign keys.
- Create the tables using SQL.
- Insert at least five student records.
- Retrieve all student records.

### **Assessment rubric**

| Assessment area                  | Marks   |
| -------------------------------- | ------- |
| Understanding database concepts  | 20      |
| Selecting data types             | 20      |
| Table creation                   | 20      |
| Primary and foreign keys         | 20      |
| SQL insert and select operations | 20      |
| **Total**                        | **100** |

## **8. Mentor's knowledge-check questions**

**Database Fundamentals Quiz**

0/4 answered

**1. What is the primary purpose of a primary key?**

Store large text

Uniquely identify a record

Connect to the internet

**2. Which data type is suitable for storing product prices?**

FLOAT

INT

DECIMAL(10,2)

**3. What does a foreign key represent?**

A reference to another table's key

A database password

A table name

**4. Why should a phone number generally be stored as VARCHAR?**

It is used in arithmetic

It can contain symbols and leading zeroes

It must be unique automatically

Submit answers

## **9. Mentor's closing message**

> A database is not just a place where we store information.
>
> It is a representation of the business world.
>
> Before writing SQL queries, understand the business entities, their attributes and their relationships.
>
> Good database design begins with good thinking.

**Today's learning outcome:** Students should be able to explain what a relational database is, create a database, create tables, select appropriate data types and identify primary and foreign keys.

## **Next TAP Database Capability Milestone**

**Database Capability – 02: Relational Database Design**

The next session should cover:

1. Business entities and attributes.
2. Primary keys and foreign keys.
3. One-to-One relationships.
4. One-to-Many relationships.
5. Many-to-Many relationships.
6. ER diagrams.
7. Database normalization – 1NF, 2NF and 3NF.

The objective is to move students from *writing SQL statements* towards *thinking like database designers*.