# **🌱 Transflower Mentor Session Notes**

# **Database Capability – 04: Entity Relationship (ER) Modeling**

TAP | Database Engineering | Design Before Development | Mentor: Ravi Sir

**Today's learning philosophy: Before creating database tables, understand the business entities and their relationships.**

> One picture can explain 500 pages of database documentation. An ER diagram is that picture.

## **1. Mentor's opening story – Think like a business architect**

Imagine Transflower wants to develop a Student Management System for its TAP program.

The management wants to maintain:

- Student information.
- Mentor information.
- Courses and learning tracks.
- Student enrollments.
- Daily attendance.
- Assignments.
- Assessment results.
- Placement readiness.

Now imagine a developer starts creating SQL tables immediately.

After a few days, the developer discovers:

- One student can enroll in multiple courses.
- One course can have multiple students.
- One student attends multiple sessions.
- One mentor can conduct multiple sessions.
- One student can submit multiple assignments.

The original database design becomes complicated.

**What was missing?**

The developer started coding before understanding the relationships between business entities.

This is where Entity Relationship Modeling becomes important.

## **2. What is Entity Relationship Modeling?**

Entity Relationship Modeling (ERM) is a technique used to represent business entities, their attributes and their relationships.

An ER model helps us understand the structure of a database before implementing it.

Three important building blocks:

**Entity**

What we store

**Attribute**

What we know

**Relationship**

How they connect

Let's understand each concept.

## **3. Entity – Identify business objects**

An entity represents something about which a business needs to store information.

For Transflower, possible entities include:

```plaintext
          TRANSFLOWER TAP
                 |
       +---------+---------+
       |         |         |
       v         v         v
    STUDENT   MENTOR    COURSE
       |
       +--------+
       |        |
       v        v
   ATTENDANCE ASSIGNMENT
       |
       v
   ASSESSMENT
```

Examples of entities:

| Entity     | Business meaning             |
| ---------- | ---------------------------- |
| Student    | Learner enrolled in TAP      |
| Mentor     | Person guiding learners      |
| Course     | Learning program or subject  |
| Session    | Scheduled learning activity  |
| Attendance | Student participation record |
| Assignment | Practical learning task      |
| Assessment | Evaluation activity          |
| Submission | Student's submitted work     |

**Mentor asks students:**

Is Student an entity or an attribute?

Answer: Student is an entity.

Is StudentName an entity or an attribute?

Answer: StudentName is an attribute of Student.

## **4. Attributes – Describe an entity**

An attribute represents a property of an entity.

Consider the Student entity.

```plaintext
       +---------------------------+
       |          STUDENT          |
       +---------------------------+
       | StudentId                 |
       | FirstName                 |
       | LastName                  |
       | Email                     |
       | Mobile                    |
       | JoiningDate               |
       +---------------------------+
```

Attributes can have different roles:

| Attribute type | Meaning                           | Example              |
| -------------- | --------------------------------- | -------------------- |
| Simple         | Cannot be meaningfully divided    | Age                  |
| Composite      | Can be divided into components    | FullName             |
| Single-valued  | One value per entity              | DateOfBirth          |
| Multi-valued   | Multiple values                   | PhoneNumbers         |
| Derived        | Calculated from another attribute | Age from DateOfBirth |
| Key            | Identifies an entity instance     | StudentId            |

For example, a student's FullName could be decomposed into FirstName and LastName.

A student's age can be calculated from DateOfBirth rather than stored permanently.

**Engineering principle:** Store facts that need to be maintained. Calculate derived information when appropriate.

## **5. Primary Key and Candidate Key**

Every entity needs a way to identify individual records.

Consider:

| StudentId | FullName       | Email               |
| --------- | -------------- | ------------------- |
| 101       | Asha Rao       | asha\@example.test  |
| 102       | Rahul Patil    | rahul\@example.test |
| 103       | Sneha Kulkarni | sneha\@example.test |

StudentId is a primary key.

Other important key concepts:

- Super Key – Any attribute combination that uniquely identifies a record.
- Candidate Key – A minimal super key.
- Primary Key – The candidate key selected as the main identifier.
- Alternate Key – A candidate key not selected as the primary key.
- Foreign Key – An attribute referencing a key in another table.
- Composite Key – A key made from multiple attributes.

For example, StudentId and Email might both be candidate keys, assuming each is unique and mandatory.

We can select StudentId as the primary key and enforce uniqueness on Email.

## **6. Relationships – Connect business entities**

Relationships explain how entities interact with each other.

Consider a TAP program.

### **A. One-to-One (1:1)**

One student has one student profile.

```plaintext
+-------------+       +----------------+
|   STUDENT   | 1---1 | STUDENT_PROFILE|
+-------------+       +----------------+
| StudentId   |       | ProfileId      |
| Name        |       | StudentId (FK) |
+-------------+       +----------------+
```

### **B. One-to-Many (1:N)**

One mentor conducts multiple sessions.

```plaintext
+-----------+          +-------------+
|  MENTOR   | 1------N |   SESSION   |
+-----------+          +-------------+
| MentorId  |          | SessionId   |
| Name      |          | MentorId FK |
+-----------+          +-------------+
```

### **C. Many-to-Many (M:N)**

Students enroll in multiple courses, and courses contain multiple students.

```plaintext
+----------+       +-------------+       +---------+
| STUDENT  | 1---N | ENROLLMENT  | N---1 | COURSE  |
+----------+       +-------------+       +---------+
|StudentId |       |StudentId FK |       |CourseId |
|Name      |       |CourseId FK  |       |Title    |
+----------+       |EnrollDate   |       +---------+
                   +-------------+
```

The Enrollment entity resolves the many-to-many relationship.

## **7. Cardinality and Participation**

This is an important concept in ER modeling.

**Cardinality** defines how many instances of one entity can relate to instances of another entity.

Examples:

- One mentor can conduct many sessions.
- One session is conducted by one mentor.
- One student can have many attendance records.
- One attendance record belongs to one student and one session.

We also describe relationships using minimum and maximum participation.

| Notation | Meaning      |
| -------- | ------------ |
| 0..1     | Zero or one  |
| 1..1     | Exactly one  |
| 0..N     | Zero or many |
| 1..N     | One or many  |

For example:

A student may not yet have any enrollments, or may have many.

Student participation in Enrollment is therefore 0..N.

An Enrollment must belong to exactly one Student, so Enrollment participation in Student is 1..1.

## **8. Practical ER Model – Transflower Student Management System**

Now let's perform a real database design exercise.

**Business requirement:**

Transflower needs an application to manage students, mentors, courses, learning sessions and attendance.

We identify the following entities:

1. Students
2. Mentors
3. Courses
4. Enrollments
5. Sessions
6. Attendance

### **Entity Relationship Diagram**

[- YouTube](https://images.openai.com/static-rsc-4/um85lW7x1Tukcr3KRa04gz-kU5D1iIwu7AprCABNDPN1jg6Zf6VGbkj03ooCOE4SSc5RUUwNZTgC9mJBpBh2E9HtBEZmS-DfTp8iHFVNoPS5M-CvpMPjjPge7EiKfICM2gaxauQ-D4SYPw6mUX9YAix-mjZ2rK77AjfTWq6h1E4?purpose=inline)

[youtube.com](https://www.youtube.com/watch?v=4CCkQBn5Fwc\&utm_source=chatgpt.com)

Here is our proposed logical model in Mermaid ER notation:

\#chatgpt-mermaid-\_r_11k\_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(13, 13, 13);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-\_r_11k\_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_11k\_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_11k\_ .error-icon{fill:rgb(243, 243, 243);}#chatgpt-mermaid-\_r_11k\_ .error-text{fill:rgb(13, 13, 13);stroke:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_11k\_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-\_r_11k\_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-\_r_11k\_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-\_r_11k\_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-\_r_11k\_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-\_r_11k\_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-\_r_11k\_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_11k\_ .marker.cross{stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_11k\_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-\_r_11k\_ p{margin:0;}#chatgpt-mermaid-\_r_11k\_ .entityBox{fill:rgb(222, 234, 251);stroke:rgb(83, 154, 248);}#chatgpt-mermaid-\_r_11k\_ .relationshipLabelBox{fill:rgb(243, 243, 243);opacity:0.7;background-color:rgb(243, 243, 243);}#chatgpt-mermaid-\_r_11k\_ .relationshipLabelBox rect{opacity:0.5;}#chatgpt-mermaid-\_r_11k\_ .labelBkg{background-color:rgba(243, 243, 243, 0.5);}#chatgpt-mermaid-\_r_11k\_ .edgeLabel{background-color:rgb(252, 252, 252);}#chatgpt-mermaid-\_r_11k\_ .edgeLabel .label rect{fill:rgb(252, 252, 252);}#chatgpt-mermaid-\_r_11k\_ .edgeLabel .label text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_11k\_ .edgeLabel .label{fill:rgb(83, 154, 248);font-size:14px;}#chatgpt-mermaid-\_r_11k\_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_11k\_ .edge-pattern-dashed{stroke-dasharray:8,8;}#chatgpt-mermaid-\_r_11k\_ .node rect,#chatgpt-mermaid-\_r_11k\_ .node circle,#chatgpt-mermaid-\_r_11k\_ .node ellipse,#chatgpt-mermaid-\_r_11k\_ .node polygon{fill:rgb(222, 234, 251);stroke:rgb(83, 154, 248);stroke-width:1px;}#chatgpt-mermaid-\_r_11k\_ .relationshipLine{stroke:rgb(143, 143, 143);stroke-width:1px;fill:none;}#chatgpt-mermaid-\_r_11k\_ .marker{fill:none!important;stroke:rgb(143, 143, 143)!important;stroke-width:1;}#chatgpt-mermaid-\_r_11k\_ [data-look=neo].labelBkg{background-color:rgba(243, 243, 243, 0.5);}#chatgpt-mermaid-\_r_11k\_ .node .neo-node{stroke:rgb(83, 154, 248);}#chatgpt-mermaid-\_r_11k\_ [data-look="neo"].node rect,#chatgpt-mermaid-\_r_11k\_ [data-look="neo"].cluster rect,#chatgpt-mermaid-\_r_11k\_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-\_r_11k\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_11k\_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-\_r_11k\_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-\_r_11k\_-gradient);stroke-width:1px;}#chatgpt-mermaid-\_r_11k\_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_11k\_ [data-look="neo"].node .neo-line path{stroke:rgb(83, 154, 248);filter:none;}#chatgpt-mermaid-\_r_11k\_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-\_r_11k\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_11k\_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-\_r_11k\_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-\_r_11k\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_11k\_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-\_r_11k\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_11k\_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}STUDENTintStudentIdPKstringFullNamestringEmailstringMobiledateJoiningDateENROLLMENTintEnrollmentIdPKintStudentIdFKintCourseIdFKdateEnrollmentDateCOURSEintCourseIdPKstringCourseNameintDurationMENTORintMentorIdPKstringMentorNamestringEmailSESSIONintSessionIdPKintCourseIdFKintMentorIdFKdatetimeStartTimedatetimeEndTimeATTENDANCEintAttendanceIdPKintStudentIdFKintSessionIdFKstringStatusregisterscontainsconductsincludeshasrecords

### **Mentor explains the model**

Notice something important.

We did not create an Attendance table containing just StudentName and Date.

Instead, Attendance connects:

- A particular student.
- A particular learning session.

This allows us to answer questions such as:

- Who attended the React session?
- Which students were absent?
- How many sessions did Asha attend?
- What was Rahul's attendance percentage?

This is the power of relational modeling.

## **9. Convert ER Model into Relational Tables**

An ER model is a conceptual representation. We transform it into relational tables for implementation.

| Entity      | Primary Key  | Important Foreign Keys |
| ----------- | ------------ | ---------------------- |
| Students    | StudentId    | —                      |
| Mentors     | MentorId     | —                      |
| Courses     | CourseId     | —                      |
| Enrollments | EnrollmentId | StudentId, CourseId    |
| Sessions    | SessionId    | CourseId, MentorId     |
| Attendance  | AttendanceId | StudentId, SessionId   |

Let's implement this in MySQL.

```sql
CREATE DATABASE TAP_ER_DB;

USE TAP_ER_DB;

CREATE TABLE Students
(
    StudentId INT PRIMARY KEY AUTO_INCREMENT,
    FullName VARCHAR(120) NOT NULL,
    Email VARCHAR(255) UNIQUE NOT NULL,
    Mobile VARCHAR(20),
    JoiningDate DATE
);

CREATE TABLE Mentors
(
    MentorId INT PRIMARY KEY AUTO_INCREMENT,
    MentorName VARCHAR(120) NOT NULL,
    Email VARCHAR(255) UNIQUE
);

CREATE TABLE Courses
(
    CourseId INT PRIMARY KEY AUTO_INCREMENT,
    CourseName VARCHAR(100) NOT NULL,
    Duration INT
);

CREATE TABLE Enrollments
(
    EnrollmentId INT PRIMARY KEY AUTO_INCREMENT,
    StudentId INT NOT NULL,
    CourseId INT NOT NULL,
    EnrollmentDate DATE NOT NULL,

    UNIQUE(StudentId, CourseId),

    FOREIGN KEY(StudentId)
        REFERENCES Students(StudentId),

    FOREIGN KEY(CourseId)
        REFERENCES Courses(CourseId)
);

CREATE TABLE Sessions
(
    SessionId INT PRIMARY KEY AUTO_INCREMENT,
    CourseId INT NOT NULL,
    MentorId INT NOT NULL,
    StartTime DATETIME NOT NULL,
    EndTime DATETIME,

    FOREIGN KEY(CourseId)
        REFERENCES Courses(CourseId),

    FOREIGN KEY(MentorId)
        REFERENCES Mentors(MentorId)
);

CREATE TABLE Attendance
(
    AttendanceId INT PRIMARY KEY AUTO_INCREMENT,
    StudentId INT NOT NULL,
    SessionId INT NOT NULL,
    Status VARCHAR(20) NOT NULL,

    UNIQUE(StudentId, SessionId),

    FOREIGN KEY(StudentId)
        REFERENCES Students(StudentId),

    FOREIGN KEY(SessionId)
        REFERENCES Sessions(SessionId)
);
```

**Design discussion:** This model assumes one mentor conducts each session and one course is associated with each session. A more advanced model can support multiple mentors or co-teaching using additional relationship tables.

## **10. ER Modeling vs Database Normalization**

Students often confuse these two concepts.

They are related, but they solve different design problems.

| ER Modeling                  | Normalization                        |
| ---------------------------- | ------------------------------------ |
| Identifies business entities | Organizes relational attributes      |
| Identifies relationships     | Reduces undesirable dependencies     |
| Defines cardinality          | Defines normal forms                 |
| Creates conceptual model     | Refines relational schema            |
| Answers what is related      | Answers how data should be organized |

Think of ER modeling as designing the blueprint of a house.

Normalization is improving the internal organization of its rooms and storage.

Both contribute to good database design.

## **11. How ER Modeling helps Full-stack Developers**

Consider a Student Attendance application.

```plaintext
       BUSINESS REQUIREMENT
                 |
                 v
          ER MODEL DESIGN
                 |
                 v
         MYSQL DATABASE
                 |
                 v
         ENTITY CLASSES
                 |
                 v
       REPOSITORY / ORM
                 |
                 v
          SERVICE LAYER
                 |
                 v
        ASP.NET CORE API
                 |
                 v
         REACT COMPONENTS
                 |
                 v
       ATTENDANCE DASHBOARD
```

An ER model can be translated into:

- MySQL tables.
- C# entity classes.
- Entity Framework Core relationships.
- Repository queries.
- REST API contracts.
- React data models.

This is why database modeling is a fundamental software engineering skill.

## **12. TAP Practical Assignment – Design an E-Commerce ER Model**

Mini Project – Database Architecture

**Problem statement:**

Design a relational database for Transflower Online Shopping.

The business wants to manage:

- Customers
- Products
- Categories
- Orders
- OrderItems
- Payments
- Shipments

### **Student tasks**

1. Identify all business entities.
2. Identify attributes for each entity.
3. Identify primary and candidate keys.
4. Identify foreign keys.
5. Draw an ER diagram.
6. Define cardinality and participation.
7. Identify many-to-many relationships.
8. Convert the model into MySQL tables.
9. Explain normalization decisions.

### **Assessment rubric**

| Assessment criteria           | Marks   |
| ----------------------------- | ------- |
| Entity identification         | 15      |
| Attribute identification      | 15      |
| Primary and candidate keys    | 15      |
| Relationship identification   | 20      |
| Cardinality and participation | 15      |
| ER diagram accuracy           | 10      |
| Relational table conversion   | 10      |
| **Total**                     | **100** |

## **13. Mentor Knowledge Check**

**ER Modeling Assessment**

0/5 answered

**1. What does an entity represent?**

A business object about which data is stored

A SQL command

A database connection

**2. What is an attribute?**

A relationship between databases

A property of an entity

A database server

**3. How is a many-to-many relationship implemented in a relational database?**

Using a junction table

Using only a VARCHAR column

Using a stored procedure

**4. A mentor conducts multiple sessions. What is this relationship?**

One-to-One

One-to-Many

Many-to-Many

**5. What does 0..N mean?**

Exactly one

Zero or many

Exactly two

Submit assessment

## **14. Mentor's closing message**

> Before writing code, understand the problem.
>
> Before creating tables, identify the entities.
>
> Before defining foreign keys, understand the relationships.
>
> Before building an application, design its data model.

**A good developer writes SQL. A good software engineer understands the data model behind the SQL.**

Today's learning outcome: Students should be able to transform business requirements into an Entity Relationship Model and convert that model into relational database tables.

## **Next TAP Learning Milestone**

Next session

# **Database Capability – 05**

**Database Constraints, Indexes and Query Performance**

Topics:

1. PRIMARY KEY and UNIQUE constraints.
2. FOREIGN KEY and referential integrity.
3. NOT NULL, DEFAULT and CHECK constraints.
4. Clustered and non-clustered index concepts.
5. B-Tree index fundamentals.
6. Query execution plans.
7. Database performance optimization.

**Learning objective:** Move from designing a correct database to building a reliable and efficient database.