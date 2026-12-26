# **Database Capability – 14: NoSQL Databases and Polyglot Persistence**

**Transflower Mentor Session | TAP Employability Series**

**Today's central question:**

*Should every type of business information in TFLCoMentor be stored in relational tables, or are there situations where a document database makes more sense?*

## **1. Mentor's goal**

By the end of this session, students should be able to:

- Explain the difference between SQL and NoSQL databases.
- Identify document, key-value, wide-column and graph databases.
- Understand MongoDB documents and collections.
- Design a basic document model.
- Decide when to use MySQL and when to consider MongoDB.
- Explain polyglot persistence using a real application scenario.

## **2. Start with a business story**

Imagine TFLCoMentor is growing.

It manages:

- Students and mentors.
- Course enrollments.
- Daily attendance.
- Assignments and assessments.
- Student learning activities.
- Mentor feedback.
- AI-generated learning recommendations.

Now consider two kinds of information.

**Information A – Attendance**

A student attends a particular session. We need to record the student, session, date and attendance status. Duplicate attendance should be prevented, and the operation must preserve data integrity.

**Information B – Learning activity**

A student explores React Hooks, asks questions, completes exercises, receives mentor feedback and records learning reflections. The structure of these activities may evolve as the platform grows.

Should both types of information always use the same database model?

That is the question NoSQL helps us explore.

## **3. SQL vs NoSQL: First principles**

[SQL vs NoSQL: Which Database Fits Your Project? | Ramotion Agency](https://images.openai.com/static-rsc-4/JmHm_8sr1du76UVgQ_sXb71YFYJ_EXwvvk3VEANWzxyZo7WJ3Lt9rvwqcUrkwt4zib2OmTbihth1d8OeWkh55ENOVhrVjHu8ZAX-hoSYx72imwRLs440LzE2FFz2ZBr9jXBCk9s-YtJ7kzPoWWOMYBy_7EQY6ntOCLc_C8v6rKg?purpose=inline)

**SQL – Relational**

Data organized into tables, rows and columns. Relationships are represented using keys.

[How to Use MongoDB for Document-Based NoSQL Databases](https://images.openai.com/static-rsc-4/IRm2vmXiHZ8FjjRv41qvtiLlJUH6jSvThOynsaQnht2To4Y38Z0zFJu6_g7JQWMf90zXUTJzOEv0KrsEllZg1Znr7lm0cSaSwGaH-374XtIB1q76dtr-gY3hWz4LsfZuPDmIb1thjx9wuNcUGKKkT9VASGxU7Q8ztIgf5GX9EcI?purpose=inline)

**NoSQL – Non-relational**

Data stored using models such as documents, key-value pairs, wide-column structures or graph relationships.

| Capability    | Relational database         | NoSQL database                                 |
| ------------- | --------------------------- | ---------------------------------------------- |
| Data model    | Tables                      | Documents, key-value, graphs, etc.             |
| Schema        | Usually predefined          | Often flexible or model-specific               |
| Relationships | Foreign keys and joins      | Embedding, references or graph edges           |
| Querying      | SQL                         | Depends on database                            |
| Transactions  | Strong support              | Varies; some support multi-record transactions |
| Typical use   | Structured business records | Workloads suited to other data models          |

**Mentor explains:** NoSQL does not mean “No SQL queries”. It commonly means “Not only SQL”.

Neither SQL nor NoSQL is universally better. Choose according to the business problem.

## **4. Four major NoSQL database categories**

[MongoDB Explained: A Beginner to Advanced Guide | by Anup Chakole | Medium](https://images.openai.com/static-rsc-4/8jMJeK6Cwix0Def-ovSj44WT_X_yofCd6Y0zsK8UkNggjKZQOiHeye9gkPm1TXVxH7aKT0tpQzE37xDnZj54ynnpBw1alrIo-CQkNwkljbkDekQXfjOQhWYo5Ronm5dv3dfJQTp4oNhW5yyhdrIhH8I4IyXd0Qy02nHJAjs4dM4?purpose=inline)

**1. Document database**

Stores data as documents, often JSON-like structures.

Example: MongoDB.

Use case: Student learning profiles, evolving activity records.

[How Redis's push-based replication works and its advantages | Arpit Bhayani posted on the topic | LinkedIn](https://images.openai.com/static-rsc-4/fonSZPZ08z5DE2KPAxp6WawhOFxfuszjwSEByHh9emh0vdZQL93q-QxW5r7460qAgeMjRlgZEN9RA9JXH-goxDE--Fynfme2Iulj0g9ZpfR5nQaYoK3fRFAXXXNCSF-Twtdx0QGAtgEUcgQ0HqDEY6fxOjsXFZDNxcJfMLZPDYw?purpose=inline)

**2. Key-value database**

Stores values associated with unique keys.

Example: Redis.

Use case: Caching, temporary session data, frequently accessed values.

[How Netflix Stores 140 Million Hours of Viewing Data Per Day](https://images.openai.com/static-rsc-4/DmbynHBQKGx2dI7BDUxf_ObqaOxCCUa5v32H4fId4Un4asGUHk7Gbxadn6936sOs2TBBJKRj0pP06uqTrzLjsI4M-AwjXfTJwd1dignG-WY0cdVvGx6ZrQzYYOtvp2QoBASFg24LjFLDcjfTgtg6u0gXIkFMeqbTbYSoKiduFMk?purpose=inline)

**3. Wide-column database**

Organizes data into rows and flexible column families, designed for particular large-scale distributed workloads.

Example: Apache Cassandra.

Use case: Large-scale distributed event and time-series workloads.

[A Knowledge Graph of Music Brand Partnerships with Neo4j — Shep Bryan](https://images.openai.com/static-rsc-4/ZAvk-3TTU4Aw4xpUeSpvrKJO7h8WnesVw4lYlMT9sqHfQabUN8Fu5DfCx9nSaqmj0BNR1Sw7WnaZR5HgAn7d5Vh4iSKc1Unxza12MpzDYQUfI1dH4gDQre0PhfwBdNjxo3A-V5BRF8pm_XKNAA9xqWPFHSHvqf6OisqQ1eqcsvM?purpose=inline)

**4. Graph database**

Stores entities as nodes and their relationships as edges.

Example: Neo4j.

Use case: Recommendation networks, knowledge graphs, relationship exploration.

**Mentor question:** If TFLCoMentor wants to recommend a student based on similar learning interests and mentor connections, which database model might help?

A graph database could be useful if relationship traversal becomes a significant requirement.

## **5. MongoDB fundamentals**

Let's focus on MongoDB because it is a useful way to learn document-oriented data modeling.

[MongoDB ACID Transactions - Keep Your Data Safe - ScaleGrid](https://images.openai.com/static-rsc-4/-ScFQh84OiQP8E9YKtGqEN9hdODfutf1Rjahmt8mfsCBGw1WyJa2UnBzsT6ubYtU4n2BqhdN-4NsNcKy5VJynogrbL4L29M-banEvFTdzqx3eFbWRZzhz3HoAAWVT43ERY6iE_15h7jwb2kDmYo3Ea90fqkj-qu62s0iYMaxe0Q?purpose=inline)

[scalegrid.io](https://scalegrid.io/blog/mongodb-acid/?utm_source=chatgpt.com)

Think of the following hierarchy:

```plaintext
MongoDB Server
     |
     +---- Database: TFLCoMentor
                |
                +---- Collection: students
                |         |
                |         +---- Document 1
                |         +---- Document 2
                |
                +---- Collection: learningActivities
                |         |
                |         +---- Document 1
                |         +---- Document 2
                |
                +---- Collection: mentorFeedback
```

| MongoDB term | Meaning                                       |
| ------------ | --------------------------------------------- |
| Database     | Container for collections                     |
| Collection   | Group of related documents                    |
| Document     | Individual record                             |
| Field        | A named value inside a document               |
| BSON         | Binary JSON format used internally by MongoDB |
| `_id`        | Unique identifier for a document              |

A MongoDB document looks similar to JSON, but MongoDB stores documents in BSON.

### **Example 1: Student document**

```javascript
{
  _id: ObjectId("65a123456789abcdef123456"),
  studentId: 101,
  fullName: "Amit Patil",
  email: "amit@example.com",
  course: {
    name: "TAP Full Stack Development",
    technology: ".NET"
  },
  skills: ["C#", "SQL", "React"],
  isActive: true
}
```

Notice something important.

In a relational database, course details might be stored in another table and connected through a foreign key.

In MongoDB, related information can be embedded inside the same document when that suits the application's access patterns.

### **Example 2: Learning activity document**

```javascript
{
  studentId: 101,
  topic: "React Hooks",
  activityDate: ISODate("2026-12-26"),
  activities: [
    {
      name: "useState",
      completed: true
    },
    {
      name: "useEffect",
      completed: true
    },
    {
      name: "Custom Hooks",
      completed: false
    }
  ],
  mentorFeedback: {
    rating: 4,
    comment: "Good practical understanding."
  }
}
```

This document can evolve as the learning platform introduces new activity types.

**Mentor explains:** Flexible schema does not mean no design. We still need to decide which information belongs together, which fields are required and how documents will be queried.

## **6. Embedding vs referencing**

This is one of the most important document-modeling decisions.

**Embedding:** Store related data inside the same document.

```plaintext
Student Document
    |
    +-- Student Details
    |
    +-- Course Details
    |
    +-- Skills
    |
    +-- Learning Preferences
```

Advantages:

- Related information can be retrieved together.
- A single-document update can be atomic.
- Fewer separate lookups may be needed.

Limitations:

- Documents can grow too large.
- Repeated information can become difficult to maintain.
- Frequently changing shared data may be better stored separately.

**Referencing:** Store related data in separate documents and connect them through identifiers.

```plaintext
Student Collection
       |
       | studentId
       |
       v
LearningActivity Collection
       |
       | studentId
       |
       v
MentorFeedback Collection
```

Advantages:

- Shared data can be maintained independently.
- Large or frequently growing collections can remain separate.
- Reduces unnecessary duplication.

Limitations:

- Multiple reads or aggregation lookups may be required.
- Application logic must maintain valid references.

**Classroom rule:** Embed data that is commonly read and belongs together. Reference data that is shared, independently managed or grows without a practical bound.

## **7. MongoDB hands-on lab**

Install MongoDB Community Server and MongoDB Shell (`mongosh`) for a local learning environment.

Use the following commands in `mongosh`.

**Step 1 – Create or switch to a database**

```javascript
use TFLCoMentor
```

**Step 2 – Insert a student**

```javascript
db.students.insertOne({
  studentId: 101,
  fullName: "Amit Patil",
  email: "amit@example.com",
  course: ".NET Full Stack",
  isActive: true
})
```

**Step 3 – Insert another student**

```javascript
db.students.insertOne({
  studentId: 102,
  fullName: "Sneha Joshi",
  email: "sneha@example.com",
  course: "Java Full Stack",
  isActive: true
})
```

**Step 4 – Retrieve students**

```javascript
db.students.find()
```

Find one student:

```javascript
db.students.findOne({
  studentId: 101
})
```

**Step 5 – Filter active students**

```javascript
db.students.find({
  isActive: true
})
```

**Step 6 – Update student information**

```javascript
db.students.updateOne(
  { studentId: 101 },
  {
    $set: {
      course: ".NET and AI Full Stack"
    }
  }
)
```

**Step 7 – Create a unique email index**

```javascript
db.students.createIndex(
  { email: 1 },
  { unique: true }
)
```

This helps enforce email uniqueness and supports queries on that field.

**Step 8 – Count active students**

```javascript
db.students.countDocuments({
  isActive: true
})
```

**Step 9 – Aggregate students by course**

```javascript
db.students.aggregate([
  {
    $group: {
      _id: "$course",
      totalStudents: { $sum: 1 }
    }
  }
])
```

These are MongoDB Shell commands, not SQL statements.

## **8. Where should TFLCoMentor store its data?**

Let's make a business-oriented decision.

| Business capability            | Possible storage | Reason                              |
| ------------------------------ | ---------------- | ----------------------------------- |
| Student registration           | MySQL            | Structured records and constraints  |
| Course enrollment              | MySQL            | Relational integrity                |
| Attendance                     | MySQL            | Reliable transactional records      |
| Payments                       | MySQL            | Strong consistency and auditability |
| Learning activity history      | MongoDB          | Evolving document structures        |
| Frequently accessed cache      | Redis            | Fast key-value access               |
| Student-mentor knowledge graph | Neo4j            | Complex relationship traversal      |

These are design options, not mandatory technology choices. MySQL can also store JSON, and MongoDB can support transactions.

## **9. What is Polyglot Persistence?**

Polyglot persistence means using more than one type of database in the same application, selecting each database according to its workload and data model.

[Beyond RDBMS: NoSQL and Polyglot Persistence — When Relational Scaling Hits Its Limits | by Arpit Srivastav | Medium](https://images.openai.com/static-rsc-4/V816L9Eda4cQBFszhzU1mbMtxhHNakJT-s7vQRPt9XYJGRufpXO0X1KEF3EL8AI96Lb8vLtJZLoiBdkcPIlBKHFUdtbMgJh6iI81ut6bhwA8d6S-XajHWg396EU8xny-OYBDjDembtjwrVNW4jbhQ4gYEecM3qrz5Bj0JE6bx28?purpose=inline)

[medium.com](https://medium.com/%40arpitsrivastav15s/beyond-rdbms-nosql-and-polyglot-persistence-when-relational-scaling-hits-its-limits-c25a69a8a219?utm_source=chatgpt.com)

```plaintext
                 TFLCoMentor
                      |
                 React Frontend
                      |
               ASP.NET Core API
                      |
                Application Services
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
      MySQL       MongoDB       Redis
          |           |           |
     Students     Learning      Cache
     Attendance   Activities    Sessions
     Enrollment   Feedback      Lookups
```

The application service decides which repository to use.

For example:

```plaintext
AttendanceService
       |
       v
AttendanceRepository
       |
       v
      MySQL

LearningActivityService
       |
       v
LearningActivityRepository
       |
       v
     MongoDB
```

Important engineering principle:

- React should not connect directly to either database.
- ASP.NET Core should enforce authentication and authorization.
- Services should enforce business rules.
- Repositories should handle database access.
- Each database should have a clear responsibility.

## **10. A practical architecture decision for TFLCoMentor**

For the first version of your Attendance functionality, start with MySQL.

Why?

1. Attendance depends on students and scheduled sessions.
2. Duplicate attendance must be prevented.
3. Attendance reports need relational queries.
4. The business rules are structured and predictable.
5. One database reduces initial development and operational complexity.

Later, when learning activity records become more varied, evaluate MongoDB.

**Mentor's advice:** Do not introduce multiple databases just because modern architectures use them. Introduce another database when a real business or technical requirement justifies it.

## **11. TAP practical assignment**



Hands-on challenge

**Build a Student Learning Activity Repository**



Your task is to create a small MongoDB-backed module for TAP.

**Requirements**

1. Create database `TFLCoMentor`.
2. Create collection `students`.
3. Insert at least five student documents.
4. Create collection `learningActivities`.
5. Store each student's learning activities.
6. Retrieve activities for a particular student.
7. Update completion status of an activity.
8. Create an index on `studentId`.
9. Generate a report showing the number of activities completed by each student.

**Business questions to answer**

- Which student completed the most learning activities?
- Which students have incomplete activities?
- Which technology topics are students exploring?
- Should mentor feedback be embedded or referenced? Explain your decision.
- Which information should remain in MySQL?

### **Assessment rubric**

| Assessment area                      | Marks   |
| ------------------------------------ | ------- |
| MongoDB setup and database creation  | 10      |
| Document design                      | 20      |
| CRUD operations                      | 20      |
| Embedding vs referencing explanation | 15      |
| Queries and aggregation              | 15      |
| Indexing                             | 10      |
| SQL vs NoSQL architecture decision   | 10      |
| **Total**                            | **100** |

## **12. Knowledge check**

**TAP Knowledge Check**

0/5 answered

**1. Which database model organizes information into JSON-like documents?**

Relational

Document

Graph

Key-value



**2. Which database is a common choice for key-value caching?**

Redis

Neo4j

MySQL

MongoDB



**3. What does embedding mean in MongoDB?**

Creating a SQL view

Storing related data inside a document

Creating a database user

Replicating a database



**4. What is polyglot persistence?**

Using only SQL

Using only MongoDB

Using multiple database technologies for suitable workloads

Avoiding databases



**5. What is a sensible starting database for TFLCoMentor Attendance?**

Neo4j

Redis only

MySQL

Cassandra



Submit answers

## **13. Employability connection**

An industry-ready developer should not simply say:

"I know MySQL and MongoDB."

They should be able to explain:

- Why did I choose this database?
- What is my document or relational data model?
- How will I query and index the data?
- What consistency requirements exist?
- How will the application access the database securely?
- What are the operational trade-offs?

That is the difference between knowing a technology and making an engineering decision.

**Mentor's closing thought:**

"Database knowledge tells you where and how data is stored. Application engineering teaches you how business logic safely communicates with that data."

The next step is to connect what we have learned about databases to a working ASP.NET Core application.