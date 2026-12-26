# **🌱 Transflower Mentor Session Notes**

## **Database Capability – 13: Database Architecture, Replication and Scalability**

**TAP | Database Engineering | Design Before Development | Mentor: Ravi Sir**

Learning theme: Design databases that can grow with the business.

## **1. Mentor's goal**

By the end of this session, TAP students should be able to:

- Understand database server architecture.
- Explain vertical and horizontal scaling.
- Understand primary and replica database architecture.
- Explain MySQL replication fundamentals.
- Understand read/write separation.
- Identify high availability requirements.
- Understand database sharding.
- Design a scalable database architecture for TFLCoMentor.

## **2. Start with a business story**

Imagine Transflower launches TFLCoMentor for 40 TAP students.

Initially, one MySQL server handles everything:

- Student registration.
- Attendance.
- Assessments.
- Mentor feedback.
- Learning progress.
- Placement readiness reports.

The system works perfectly.

Then the business grows:

- 4,000 students.
- 200 mentors.
- 50 administrators.
- Multiple training batches.
- Thousands of daily API requests.

Suddenly, the database server becomes a bottleneck.

The business owner asks:

> "Can we distribute database workload instead of depending on one database server?"

This is where database architecture and scalability become important.

## **3. Understand database server architecture**

A database server is more than a database file. It is a software system responsible for managing connections, queries, memory, storage and transactions.

A simplified MySQL architecture:

```plaintext
             Client Applications
                     |
                     v
              MySQL Connector
                     |
                     v
             Connection Manager
                     |
                     v
                SQL Layer
                     |
          +----------+----------+
          |          |          |
          v          v          v
        Parser    Optimizer   Executor
          |          |          |
          +----------+----------+
                     |
                     v
               Storage Engine
                     |
                     v
                InnoDB
                     |
          +----------+----------+
          |          |          |
          v          v          v
       Buffer     Redo Log   Data Files
        Pool
```

### **Understand the responsibilities**

| Component          | Responsibility                              |
| ------------------ | ------------------------------------------- |
| Connection Manager | Manages client connections                  |
| Parser             | Checks SQL syntax                           |
| Optimizer          | Chooses an execution plan                   |
| Executor           | Executes the query plan                     |
| InnoDB             | Manages transactional table storage         |
| Buffer Pool        | Caches frequently accessed data and indexes |
| Redo Log           | Supports crash recovery                     |
| Data Files         | Persist database information                |

**Mentor asks:** Why does MySQL need a buffer pool?

Because accessing memory is generally faster than repeatedly reading data from disk. The buffer pool caches frequently used pages.

## **4. Vertical scaling**

Suppose TFLCoMentor's database is slow because the server has limited resources.

One approach is to upgrade the existing server.

This is called vertical scaling.

```plaintext
        BEFORE SCALING

        MySQL Server
        4 CPU Cores
        8 GB RAM
             |
             v
        Performance
        Bottleneck


        AFTER SCALING

        MySQL Server
        16 CPU Cores
        64 GB RAM
             |
             v
        More Resources
        Higher Capacity
```

Possible upgrades:

- More CPU cores.
- More RAM.
- Faster SSD storage.
- Higher disk throughput.
- Better network capacity.

Advantages:

- Relatively simple architecture.
- No immediate need to distribute database writes.
- Existing application code may require fewer changes.

Limitations:

- Hardware has practical limits.
- Larger servers can become expensive.
- A single server can still be a single point of failure.

## **5. Horizontal scaling**

Instead of upgrading one server, we distribute workload across multiple database servers.

```plaintext
                 Application
                      |
                      v
                Database Router
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
       Server 1    Server 2    Server 3
```

Horizontal scaling can involve:

- Replication.
- Read/write separation.
- Sharding.
- Distributed database architectures.

Advantages:

- Workload can be distributed.
- Capacity can grow by adding servers.
- Replicas can help improve read availability.

Limitations:

- More operational complexity.
- Replication lag must be considered.
- Distributed writes and transactions become harder.
- Application architecture may need changes.

## **6. Database replication**

Imagine TFLCoMentor has one database server handling both writes and reads.

Every student opens the attendance dashboard. Thousands of SELECT queries are executed.

At the same time, mentors are marking attendance.

We can introduce read replicas.

A primary database handles writes. Replica databases receive changes from the primary and can serve selected read workloads.

**Primary–replica architecture**

```plaintext
              ASP.NET Core API
                     |
               +-----+-----+
               |           |
               v           v
            WRITE        READ
               |           |
               v           v
         Primary DB    Read Router
                           |
                     +-----+-----+
                     |           |
                     v           v
                 Replica 1   Replica 2
```

Replication copies database changes from the primary to replicas. It does not automatically guarantee that every replica is immediately up to date.

### **What is a primary database?**

The primary database accepts the authoritative write operations in this architecture.

Examples:

- Insert attendance.
- Register a student.
- Update assessment results.
- Record mentor feedback.

### **What is a replica database?**

A replica receives replicated changes and can serve suitable read operations.

Examples:

- Display attendance history.
- Generate reports.
- Display course information.
- Read student dashboards.

## **7. How MySQL replication works**

MySQL replication commonly uses binary logs.

The primary records database changes in its binary log. A replica retrieves and applies those changes.

```plaintext
              PRIMARY DATABASE
                     |
                     v
                Binary Log
                     |
                     v
             Replication Receiver
                     |
                     v
              Relay Log (Replica)
                     |
                     v
             Replication Applier
                     |
                     v
              REPLICA DATABASE
```

Conceptual steps:

1. Application writes data to the primary.
2. Primary records changes in its binary log.
3. Replica connects to the primary.
4. Replica retrieves binary log events.
5. Replica processes the received events.
6. Replica data becomes synchronized, subject to replication delay.

MySQL supports different replication configurations, including asynchronous and semisynchronous replication. The exact behaviour depends on configuration and version.

## **8. Replication lag: An important problem**

Suppose a mentor marks attendance as Present.

The write succeeds on the primary database. But the replica has not yet applied that change.

The student immediately opens the dashboard. The dashboard reads from the replica and displays old attendance information.

This is called **replication lag**.

```plaintext
       Mentor marks attendance
                  |
                  v
             Primary DB
          Status = Present
                  |
                  | Replication delay
                  v
             Replica DB
          Status = Pending
```

This is why not every read should automatically go to a replica.

### **Read-after-write consistency**

For important workflows, the application may read from the primary immediately after a write.

For example:

- Student marks attendance.
- API confirms the operation.
- Student immediately views the updated attendance.

A practical routing policy:

| Operation                            | Database destination                |
| ------------------------------------ | ----------------------------------- |
| Insert attendance                    | Primary                             |
| Update student profile               | Primary                             |
| Immediately verify a write           | Primary                             |
| Historical attendance report         | Replica, if acceptable              |
| Analytics dashboard                  | Replica, if acceptable              |
| Financial or critical business state | Primary or consistency-aware design |

**Mentor's lesson:** Replicas improve read capacity, but they introduce a consistency consideration.

## **9. MySQL replication concepts students should know**

| Concept              | Explanation                                                               |
| -------------------- | ------------------------------------------------------------------------- |
| Binary log           | Records changes on the primary                                            |
| Relay log            | Stores events received by a replica                                       |
| Replication receiver | Retrieves changes from the primary                                        |
| Replication applier  | Applies changes on the replica                                            |
| GTID                 | Globally identifies a transaction in supported replication configurations |
| Replication lag      | Delay between primary commit and replica application                      |
| Failover             | Promoting a suitable replica when the primary fails                       |

Useful diagnostic commands on a MySQL server:

```sql
SHOW BINARY LOGS;
```

On a replica, depending on MySQL version:

```sql
SHOW REPLICA STATUS\G
```

This displays replication status, including source connection information and replication delay indicators.

For a real replication lab, students need two MySQL server instances with unique `server_id` values, network connectivity, replication users and correctly configured binary logging. Replication setup should be performed in an isolated lab environment before attempting it on production data.

## **10. Read/write separation**

Now think about the TFLCoMentor application.

A typical dashboard might execute 20 SELECT queries but only one INSERT or UPDATE.

If all requests go to the same database server, read traffic competes with write traffic.

We can separate them at the application data-access layer.

```plaintext
             React Application
                    |
                    v
             ASP.NET Core API
                    |
                    v
             Attendance Service
                    |
              Data Access Layer
                    |
             +------+------+
             |             |
             v             v
        Write Repository  Read Repository
             |             |
             v             v
          Primary DB    Replica DB
```

Example application logic:

```csharp
public class AttendanceService
{
    private readonly IAttendanceWriteRepository _writer;
    private readonly IAttendanceReadRepository _reader;

    public AttendanceService(
        IAttendanceWriteRepository writer,
        IAttendanceReadRepository reader)
    {
        _writer = writer;
        _reader = reader;
    }

    public async Task MarkAttendanceAsync(
        Attendance attendance)
    {
        await _writer.InsertAsync(attendance);
    }

    public async Task<Attendance?> GetAttendanceAsync(
        int studentId,
        int sessionId)
    {
        return await _reader.GetAsync(
            studentId,
            sessionId);
    }
}
```

This illustrates separation of responsibilities. In a production design, the read repository should route consistency-sensitive reads to the primary when necessary.

## **11. High availability**

Imagine the primary database server suddenly becomes unavailable.

Can the application continue working?

High availability (HA) is the design of a system to reduce downtime and maintain service availability when failures occur.

A simplified architecture:

```plaintext
              Application
                   |
                   v
            Database Endpoint
                   |
             Failover Manager
                   |
           +-------+-------+
           |               |
           v               v
        Primary         Replica
        (Active)        (Standby)
```

If the primary fails, a suitable replica may be promoted and the application redirected.

But this process is not simply switching a connection string.

A proper failover strategy considers:

- Whether the replica has received all required transactions.
- Whether the replica is healthy.
- Whether the old primary is truly unavailable.
- Whether the old primary can accidentally accept writes after failover.
- How clients reconnect.
- How the system prevents split-brain situations.
- Whether data loss is acceptable under the chosen replication mode.

**Important:** Replication alone is not a complete backup strategy. Accidental deletion on the primary can also replicate to replicas. Maintain independent backups and test recovery.

## **12. Database sharding**

Now imagine TFLCoMentor grows to serve multiple training centers across India.

A single database may eventually become a capacity or operational bottleneck.

Instead of storing every student's data on one database server, we can partition data horizontally across multiple database servers.

This is called **sharding**.

Example: Shard by student ID range.

```plaintext
              TFLCoMentor Application
                         |
                         v
                   Shard Router
                         |
            +------------+------------+
            |            |            |
            v            v            v
        Shard 1       Shard 2       Shard 3
        Students      Students      Students
        1 - 1000      1001-2000     2001-3000
```

Each shard holds a different subset of the data.

### **Possible sharding strategies**

| Strategy       | Example                                        |
| -------------- | ---------------------------------------------- |
| Range-based    | Student IDs 1–1000 in Shard 1                  |
| Hash-based     | Hash(StudentId) determines shard               |
| Location-based | Different training centers on different shards |
| Tenant-based   | Each organization assigned a shard             |

### **Example: Hash-based sharding**

Conceptually:

```plaintext
Shard Number = HASH(StudentId) MOD 3
```

A student ID is mapped to one of three shards.

For example, the application calculates which database contains that student's records.

### **Advantages**

- Distributes storage and workload.
- Allows horizontal growth.
- Can isolate tenant workloads.
- Reduces the size of individual data partitions.

### **Challenges**

- Cross-shard JOINs are more complex.
- Transactions across shards are difficult.
- Data migration requires planning.
- Unique IDs must be designed carefully.
- Rebalancing shards can be operationally expensive.

**Mentor's advice:** Do not introduce sharding just because a system is growing. First measure the bottleneck and consider indexing, query tuning, caching, vertical scaling and read replicas.

## **13. Vertical scaling vs replication vs sharding**

These three approaches solve different problems.

| Approach         | What changes?               | Main purpose                           |
| ---------------- | --------------------------- | -------------------------------------- |
| Vertical scaling | Bigger server               | Increase capacity of one server        |
| Replication      | Additional copies of data   | Improve read capacity and availability |
| Sharding         | Data divided across servers | Distribute storage and workload        |

Remember:

- Replication copies data.
- Sharding divides data.
- Vertical scaling increases the resources of one server.

## **14. TFLCoMentor: A scalable architecture**

A possible future architecture:

```plaintext
                 React Frontend
                       |
                       v
                ASP.NET Core API
                       |
                 Load Balancer
                       |
             +---------+---------+
             |         |         |
             v         v         v
           API 1     API 2     API 3
             |         |         |
             +---------+---------+
                       |
                       v
                 Data Access Layer
                       |
                +------+------+
                |             |
                v             v
            Write Path     Read Path
                |             |
                v             v
             Primary       Read Router
                |             |
                |       +-----+-----+
                |       |           |
                |       v           v
                |    Replica 1   Replica 2
                |
                v
           Binary Logs
                |
                v
           Replication
```

This is a possible growth architecture, not a requirement for the first version of TFLCoMentor.

For the initial Attendance module, one well-configured MySQL server, appropriate indexes, connection pooling and reliable backups are a sensible starting point. Introduce replicas or sharding only when actual workload and availability requirements justify them.

## **15. Practical lab: Understand primary and replica databases**

**Lab objective:** Understand how a primary database and replica database work together.

Students can use two local MySQL server instances or two isolated machines.

### **Step 1: Prepare two MySQL instances**

```plaintext
MySQL Instance 1
Port: 3306
server_id: 1
Role: Primary

MySQL Instance 2
Port: 3307
server_id: 2
Role: Replica
```

Each instance needs its own configuration and data directory.

### **Step 2: Configure the primary**

In the primary server configuration:

```ini
[mysqld]
server_id=1
log_bin=mysql-bin
binlog_format=ROW
```

Restart the server and verify:

```sql
SHOW VARIABLES LIKE 'log_bin';
SHOW VARIABLES LIKE 'server_id';
```

### **Step 3: Create a replication account**

On the primary:

```sql
CREATE USER 'replica_user'@'%'
IDENTIFIED BY 'ReplaceWithStrongSecret!';

GRANT REPLICATION SLAVE
ON *.*
TO 'replica_user'@'%';
```

For MySQL compatibility, `REPLICATION SLAVE` is the privilege name used by many MySQL 8 configurations; newer versions may also document the terminology `REPLICATION REPLICA`. Restrict the account's host instead of using `%` in a real deployment.

### **Step 4: Configure the replica**

```ini
[mysqld]
server_id=2
relay_log=relay-bin
```

Restart the replica server.

### **Step 5: Understand replication setup**

Replication setup requires a consistent initial copy of the primary's data and matching binary-log coordinates or GTID configuration.

For a classroom demonstration, follow the setup procedure for your installed MySQL version. Avoid improvising production replication commands: incorrect starting positions or inconsistent initial data can lead to missing or duplicated changes.

### **Step 6: Verify replication**

On the replica:

```sql
SHOW REPLICA STATUS\G
```

Inspect the connection and replication thread status, last errors and lag indicators.

### **Step 7: Test the concept**

1. Insert a test student into the primary.
2. Check whether the student appears on the replica.
3. Update the student's record.
4. Observe how the change reaches the replica.
5. Discuss what happens when the replica is temporarily disconnected.



Lab outcome

&#x20;Students understand how changes travel from a primary MySQL server to a replica.



## **16. TAP practical assignment**

**Project: Design a scalable TFLCoMentor database architecture**

Business problem:

TFLCoMentor is expanding from one training batch to multiple batches, centers and thousands of learners.

Design a database architecture that can support growth.

### **Student tasks**

1. Draw the existing single-server database architecture.
2. Explain vertical scaling.
3. Draw a primary–replica architecture.
4. Explain MySQL binary-log-based replication.
5. Demonstrate the concept using two local MySQL instances.
6. Explain replication lag and read-after-write consistency.
7. Design a read/write separation strategy.
8. Explain database failover and high availability.
9. Design a sharding strategy for multiple training centers.
10. Compare vertical scaling, replication and sharding.
11. Recommend an architecture for the current TFLCoMentor Attendance module.
12. Explain why independent backups are still required.

### **Assessment rubric**

| Assessment area                 | Marks   |
| ------------------------------- | ------- |
| Database architecture diagram   | 10      |
| Vertical and horizontal scaling | 10      |
| Replication fundamentals        | 15      |
| Primary–replica lab             | 15      |
| Read/write separation           | 10      |
| Replication lag and consistency | 10      |
| High availability and failover  | 10      |
| Sharding strategy               | 10      |
| Architecture recommendation     | 10      |
| **Total**                       | **100** |

## **17. Mentor knowledge check**

**Test your understanding**

0 / 4 answered

**1. What is vertical scaling?**

Adding more database replicas

Increasing resources of an existing server

Dividing records among shards

Moving all data to a different table

**2. What is the primary purpose of database replication?**

Copy changes from one database server to another

Delete old database records

Replace SQL queries

Create database tables automatically

**3. What is replication lag?**

Time taken to create an index

Delay before replica applies primary changes

Time required to create a user

Database backup duration

**4. What does sharding mean?**

Creating more indexes on one table

Dividing data across multiple database servers

Creating a database backup

Compressing SQL statements

Submit answers

## **18. Mentor's closing message**

Students, think about the journey.

We started with one database table. We learned how to create tables, connect them through relationships, write queries, create indexes, manage transactions, maintain audit history, secure access and recover data.

Now we are learning how databases grow.

A professional software engineer should not immediately introduce complex infrastructure. First understand the business workload. Measure performance. Identify bottlenecks. Then select the right architectural solution.

**Do not scale because technology is exciting. Scale because the business needs it.**

## **19. Next TAP learning milestone**

**Database Capability – 14: NoSQL Databases and Polyglot Persistence**

Upcoming topics:

- Relational databases vs NoSQL databases.
- Document databases.
- Key-value databases.
- Column-family databases.
- Graph databases.
- MongoDB fundamentals.
- Document modeling.
- Choosing SQL or NoSQL for a business problem.
- Polyglot persistence in modern applications.
- Combining MySQL and MongoDB in an application architecture.

**Business question for the next session:**

*"Should every type of business information in TFLCoMentor be stored in relational tables, or are there situations where a document database makes more sense?"*

That question takes us from relational database engineering to modern data architecture.