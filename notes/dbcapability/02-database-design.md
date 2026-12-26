# **🌱 Transflower Mentor Session Notes**

# **Database Capability – 02: Relational Database Design**

TAP | Foundation Module | Database Engineering | Mentor: Ravi Sir

**Today's learning philosophy: Don't start designing tables. First understand the business relationships.**

## **1. Mentor's opening story – Think like a business analyst**

Imagine Transflower is managing its TAP program.

There are 40 students. Each student enrolls in a course. A course can have many students. A mentor can guide multiple students.

Now consider these questions:

- Can one student enroll in multiple courses?
- Can one course have multiple students?
- Can one mentor guide multiple students?
- Can a student have multiple mentors?

These are not programming questions.

These are **business relationship questions**.

A database designer must understand these relationships before creating database tables.

## **2. What is relational database design?**

Relational database design is the process of organizing business information into related tables.

Consider an online shopping application.

[Typed Query Builders: Kysely vs. Drizzle](https://images.openai.com/static-rsc-4/Ffk1VjdPmM9EdA-cL6IEstQcVFRrL4tVm2xSAbBzYZdzmtwdqUqms1seopl661g7Ya5zaEpLOWhqniMhAB7oOUQZXOO7kXvVCYcoiN_z3C-kO4vhnb0KZt6oYopGV3kzaL765zf3HayaANueyAgeCzczGihZDlCvkGE0DA_8_Xs?purpose=inline)

[marmelab.com](https://marmelab.com/blog/2025/06/26/kysely-vs-drizzle.html?utm_source=chatgpt.com)

The application has different business entities:

```plaintext
E-Commerce Application
       |
       +---- Customers
       |
       +---- Products
       |
       +---- Orders
       |
       +---- Payments
       |
       +---- Shipments
```

Each entity represents something important in the business.

We create tables to store information about these entities.

## **3. Understand Primary Key and Foreign Key**

Let's take the Customers and Orders tables.

**Customers table**

| CustomerId (PK) | CustomerName |
| --------------- | ------------ |
| 101             | Asha         |
| 102             | Rahul        |
| 103             | Sneha        |

**Orders table**

| OrderId (PK) | CustomerId (FK) | Amount |
| ------------ | --------------- | ------ |
| 501          | 101             | 5000   |
| 502          | 101             | 2500   |
| 503          | 102             | 3500   |

Observe the relationship.

Asha has placed two orders.

Rahul has placed one order.

Sneha has not placed any orders.

Here:

- CustomerId in Customers is the Primary Key.
- CustomerId in Orders is the Foreign Key.
- OrderId uniquely identifies each order.

**Mentor explains:**

A primary key identifies a record.

A foreign key establishes a relationship between records.

### **SQL implementation**

```sql
CREATE TABLE Customers
(
    CustomerId INT PRIMARY KEY,
    CustomerName VARCHAR(100) NOT NULL
);

CREATE TABLE Orders
(
    OrderId INT PRIMARY KEY,
    CustomerId INT NOT NULL,
    Amount DECIMAL(10,2),

    FOREIGN KEY (CustomerId)
        REFERENCES Customers(CustomerId)
);
```

The database now enforces referential integrity: an order cannot reference a customer that does not exist.

## **4. Understanding database relationships**

There are three important relationship types.

### **A. One-to-One (1:1)**

One person has one passport record.

[ER DIAGRAM & ER MODELING IN DBMS | PPTX](https://images.openai.com/static-rsc-4/dFuxEd99cXMVxMlgOD7qg2GNWRunpXOiSDiBlkpMK-39TQhRg5A8ZfrOfsv1hwfIq0bu7tGI2eZmwoydy-d9N54s0brEI2y7ZPfRv4Qil4U7MVxM-GtCfa99duKXN-9Sa6BBbPzsXTAgUkugxNlJa9eB0yYR4Pb6FBdItlIhes0?purpose=inline)

[slideshare.net](https://www.slideshare.net/slideshow/er-diagram-er-modeling-in-dbms/239913348?utm_source=chatgpt.com)

```plaintext
PERSON                 PASSPORT
+-----------+          +-------------+
| PersonId  |  1 ---- 1| PassportId  |
| Name      |          | PersonId FK |
+-----------+          +-------------+
```

Business examples:

- Employee and employee profile.
- User and user preferences.
- Person and passport.

A foreign key with a UNIQUE constraint can enforce this relationship.

### **B. One-to-Many (1:N)**

One customer can place multiple orders.

[Denormalization | System Design](https://images.openai.com/static-rsc-4/VejSPMpyVU7h-Mqp6jPlbS5nvOqRep6publNUzDAQaCHp0z0y9lYfe6F8679EHmR2S2pIHVLhpRLRi2EFKpg32BxJYs-86Wn7Lfq4aKOoO1tUax4jb9RbuR_MrZ0oN0QrWgJGc7KRTQIa9wmyPe8YNdEfPDrmdIXhidpIdjx4TI?purpose=inline)

[algomaster.io](https://algomaster.io/learn/system-design/denormalization?utm_source=chatgpt.com)

```plaintext
CUSTOMER                 ORDERS
+------------+           +------------+
| CustomerId |  1 ----- N| OrderId    |
| Name       |           | CustomerId |
+------------+           +------------+
```

Business examples:

- Department → Employees.
- Customer → Orders.
- Mentor → Sessions.

The foreign key is placed on the many side.

### **C. Many-to-Many (M:N)**

One student can enroll in multiple courses.

One course can contain multiple students.

[Data Modeling Components. Data Modeling 101: Before You Dive into… | by Hazal Sener | Medium](https://images.openai.com/static-rsc-4/uYWKgG2dxpBNhOU5k6TBmjc4wQHEHljNmCmY3on_kdCoRtzvHUZntIp2dKcBl8alpEg7gxaK8CLfDLGmnficBJot7d4eDsfA1XPM_9tlsH0OKcrfkYUPzXAFGdeLA2C0488xJp7Rt_OIte3Dw_g67XnsaCj5tdjA2MXA_xnjjeg?purpose=inline)

[medium.com](https://medium.com/%40hzlsener/database-modeling-components-692e9fc6961c?utm_source=chatgpt.com)

```plaintext
STUDENTS              ENROLLMENTS             COURSES
+-----------+         +-------------+         +-----------+
| StudentId |  1 --- N| StudentId FK|N --- 1  | CourseId  |
| Name      |         | CourseId FK |         | Title     |
+-----------+         | EnrollDate  |         +-----------+
                      +-------------+
```

We introduce an intermediate table called `Enrollments`.

This is also known as a junction table or bridge table.

**Important engineering principle:** Relational databases generally implement many-to-many relationships through an intermediate table.

## **5. Hands-on Lab – Design TAP Database**

Now let's design a real database for Transflower.

**Business requirement:**

Transflower wants to manage students, courses, mentors and student enrollments.

### **Step 1 – Identify entities**

```plaintext
TAP DATABASE
     |
     +---- Students
     |
     +---- Courses
     |
     +---- Mentors
     |
     +---- Enrollments
```

### **Step 2 – Identify attributes**

**Students**

| Column      | Type         | Constraint |
| ----------- | ------------ | ---------- |
| StudentId   | INT          | PK         |
| FullName    | VARCHAR(120) | NOT NULL   |
| Email       | VARCHAR(255) | UNIQUE     |
| Mobile      | VARCHAR(20)  |            |
| JoiningDate | DATE         |            |

**Courses**

| Column      | Type         | Constraint |
| ----------- | ------------ | ---------- |
| CourseId    | INT          | PK         |
| CourseName  | VARCHAR(100) | NOT NULL   |
| Duration    | INT          |            |
| Description | TEXT         |            |

**Mentors**

| Column     | Type         | Constraint |
| ---------- | ------------ | ---------- |
| MentorId   | INT          | PK         |
| MentorName | VARCHAR(120) | NOT NULL   |
| Email      | VARCHAR(255) | UNIQUE     |

**Enrollments**

| Column         | Type        | Constraint |
| -------------- | ----------- | ---------- |
| EnrollmentId   | INT         | PK         |
| StudentId      | INT         | FK         |
| CourseId       | INT         | FK         |
| EnrollmentDate | DATE        |            |
| Status         | VARCHAR(30) |            |

### **Step 3 – Create tables using MySQL**

```sql
CREATE DATABASE TAPDatabase;

USE TAPDatabase;

CREATE TABLE Students
(
    StudentId INT PRIMARY KEY AUTO_INCREMENT,
    FullName VARCHAR(120) NOT NULL,
    Email VARCHAR(255) UNIQUE,
    Mobile VARCHAR(20),
    JoiningDate DATE
);

CREATE TABLE Courses
(
    CourseId INT PRIMARY KEY AUTO_INCREMENT,
    CourseName VARCHAR(100) NOT NULL,
    Duration INT,
    Description TEXT
);

CREATE TABLE Mentors
(
    MentorId INT PRIMARY KEY AUTO_INCREMENT,
    MentorName VARCHAR(120) NOT NULL,
    Email VARCHAR(255) UNIQUE
);

CREATE TABLE Enrollments
(
    EnrollmentId INT PRIMARY KEY AUTO_INCREMENT,

    StudentId INT NOT NULL,
    CourseId INT NOT NULL,

    EnrollmentDate DATE,
    Status VARCHAR(30),

    FOREIGN KEY (StudentId)
        REFERENCES Students(StudentId),

    FOREIGN KEY (CourseId)
        REFERENCES Courses(CourseId),

    UNIQUE (StudentId, CourseId)
);
```

We have now established the student-course many-to-many relationship.

The UNIQUE constraint prevents the same student from being enrolled in the same course twice.

*Design consideration:* The simple schema above does not yet associate mentors with courses or students. That will be a separate business relationship.

## **6. Introduction to Database Normalization**

Now let's discuss an important database design concept.

Imagine someone creates this table:

| StudentName | Course1 | Course2 | Mentor |
| ----------- | ------- | ------- | ------ |
| Asha        | C#      | React   | Ravi   |
| Rahul       | Python  | SQL     | Amit   |

What problems can you identify?

- What happens when a student enrolls in five courses?
- What happens when the course name changes?
- What happens when mentor information needs updating?
- How do we search all students enrolled in React?

This design creates duplication and makes changes difficult.

Normalization helps us organize data into well-structured tables.

### **First Normal Form (1NF)**

Each column should contain atomic values, with no repeating groups.

Bad design:

| StudentId | Courses        |
| --------- | -------------- |
| 1         | C#, React, SQL |

Better design:

| StudentId | Course |
| --------- | ------ |
| 1         | C#     |
| 1         | React  |
| 1         | SQL    |

### **Second Normal Form (2NF)**

A table must satisfy 1NF, and every non-key attribute must depend on the whole candidate key, not just part of a composite candidate key.

For example, consider:

```plaintext
ENROLLMENT_DETAILS

StudentId
CourseId
StudentName
CourseName
EnrollmentDate
```

Assume the composite primary key is `(StudentId, CourseId)`.

But:

- StudentName depends only on StudentId.
- CourseName depends only on CourseId.
- EnrollmentDate depends on both.

Therefore, separate student and course information into their respective tables.

### **Third Normal Form (3NF)**

A table must satisfy 2NF and have no transitive dependencies of non-key attributes on a candidate key.

Example:

```plaintext
EMPLOYEE

EmployeeId
EmployeeName
DepartmentId
DepartmentName
```

DepartmentName depends on DepartmentId rather than directly on EmployeeId.

Separate the Department information:

```plaintext
EMPLOYEES
----------
EmployeeId
EmployeeName
DepartmentId

DEPARTMENTS
-----------
DepartmentId
DepartmentName
```

**Remember:**

- 1NF – Atomic values.
- 2NF – No partial dependency.
- 3NF – No transitive dependency.

Normalization helps reduce duplication and prevent insertion, update and deletion anomalies.

## **7. How does database design influence application architecture?**

This is where database design meets software engineering.

```plaintext
              BUSINESS REQUIREMENTS
                       |
                       v
                 ENTITY MODEL
                       |
                       v
                ER DIAGRAM
                       |
                       v
                DATABASE SCHEMA
                       |
                       v
                SQL TABLES
                       |
                       v
             REPOSITORY / ORM
                       |
                       v
                SERVICE LAYER
                       |
                       v
                REST WEB API
                       |
                       v
                REACT UI
```

A developer should not randomly create tables while writing application code.

Understand the business domain, identify entities, define relationships, design the schema, and then implement the application.

This is the foundation of domain-driven thinking.

## **8. TAP Student Practical Assignment**

Mini Project – Database Design

**Problem statement: Design a database for an Online Shopping System.**

Create the following entities:

1. Customers
2. Products
3. Orders
4. OrderItems
5. Payments
6. Categories

Your responsibilities:

- Identify attributes for every entity.
- Select primary keys.
- Define foreign keys.
- Draw an ER diagram.
- Identify 1:1, 1:N and M:N relationships.
- Convert the ER diagram into SQL tables.
- Apply normalization up to 3NF where appropriate.

### **Assessment rubric**

| Assessment criteria      | Marks   |
| ------------------------ | ------- |
| Entity identification    | 15      |
| Attribute identification | 15      |
| Primary and foreign keys | 15      |
| Relationship design      | 20      |
| ER diagram               | 15      |
| Normalization            | 20      |
| **Total**                | **100** |

## **9. Mentor's knowledge-check**

**Relational Database Quiz**

0/5 answered

**1. Where should a foreign key normally be placed in a one-to-many relationship?**

On the one side

On the many side

In a separate database



**2. How do we implement a many-to-many relationship?**

Using a junction table

Using only a primary key

Using a VARCHAR column



**3. What does 1NF primarily require?**

Atomic column values

No foreign keys

Every table must have five columns



**4. What does 2NF eliminate?**

Partial dependencies

All indexes

All relationships



**5. What does 3NF address?**

Transitive dependencies

Browser dependencies

Duplicate application code



Submit quiz

## **10. Mentor's closing message**

> A good programmer knows how to write SQL.
>
> A good database designer knows how to organize information.
>
> A good software engineer understands why that information exists and how it supports the business.

**Today's learning outcome:** Students should be able to transform business requirements into relational database structures using entities, attributes, keys, relationships and normalization.

## **Next TAP learning milestone**

**Database Capability – 03: SQL Querying and Data Manipulation**

- SELECT, WHERE and ORDER BY
- INSERT, UPDATE and DELETE
- Aggregate functions
- GROUP BY and HAVING
- INNER JOIN, LEFT JOIN and RIGHT JOIN
- Subqueries
- Practical reporting using the TAP database

The next step is to move from designing a database to asking meaningful business questions using SQL.