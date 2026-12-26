# **🌱 Transflower Mentor Session Notes**

## **Database Capability – 11: Database Backup, Restore and Recovery**

**TAP | Database Engineering | Design Before Development | Mentor: Ravi Sir**

Learning theme: Data is a business asset. Protect it, recover it and verify it.

## **1. Mentor's goal**

By the end of this session, TAP students should be able to:

- Explain why database backups are essential.
- Understand logical and physical backups.
- Create MySQL database backups.
- Restore a database from a backup.
- Understand full, incremental and differential backup concepts.
- Explain binary logs and point-in-time recovery.
- Design a basic backup strategy for TFLCoMentor.

## **2. Start with a business story**

Imagine that Transflower has been using TFLCoMentor for six months.

The system contains:

- 100 student profiles.
- Daily attendance records.
- Course enrollment information.
- Assessment results.
- Mentor feedback.
- Student project progress.
- Placement readiness reports.

One morning, the database server stops working.

The application cannot display attendance. Mentors cannot review assessments. Students cannot see their progress.

The business owner asks:

> "Can we recover yesterday's student records? Can we restore the system without losing months of learning history?"

This is why database backup and recovery are important.

**Mentor's principle:** A database is not reliable merely because it stores data. It becomes reliable when the organization can recover that data.

## **3. What is a database backup?**

A backup is a copy of database data and related database objects, created so that they can be restored if the original data becomes unavailable or damaged.

Think about taking a photocopy of an important document.

If the original document is lost, you have another copy.

Similarly, database backups protect against:

- Accidental deletion.
- Application bugs.
- Hardware failures.
- Database corruption.
- Ransomware and malicious activity.
- Human errors.
- Infrastructure failures.

### **Database backup lifecycle**

```plaintext
       Production Database
                |
                v
         Backup Process
                |
                v
          Backup File
                |
                v
       Secure Backup Storage
                |
                v
       Restore When Required
                |
                v
       Recovered Database
```

## **4. Types of database backups**

There are different ways to back up a database.

### **A. Logical backup**

A logical backup stores database structures and data as SQL statements or another logical representation.

For MySQL, a common tool is `mysqldump`.

Example output:

```sql
CREATE TABLE Students (
    StudentId INT PRIMARY KEY,
    FullName VARCHAR(100)
);

INSERT INTO Students
VALUES (1, 'Aarav Patil');
```

Advantages:

- Portable across compatible MySQL environments.
- Easy to inspect.
- Useful for migrating databases.
- Can selectively back up databases or tables.

Limitations:

- Large databases may take longer to dump and restore.
- Consistency and locking behaviour must be considered.
- It may not preserve every server-level configuration or account.

### **B. Physical backup**

A physical backup copies database files and storage structures.

For MySQL InnoDB, this can include data files, tablespaces and related storage information.

Advantages:

- Useful for large databases.
- Can support faster recovery.
- Useful for server-level disaster recovery.

Limitations:

- More dependent on MySQL version, configuration and storage compatibility.
- Requires appropriate backup tooling and procedures.
- Raw file copying while the server is running is not automatically a safe backup method.

### **Comparison**

| Logical backup                   | Physical backup                                        |
| -------------------------------- | ------------------------------------------------------ |
| Exports logical objects and data | Copies database storage files                          |
| Often SQL-based                  | File-based                                             |
| Useful for migration             | Useful for large-scale recovery                        |
| Can restore selected objects     | Often restores a larger storage unit                   |
| Example: `mysqldump`             | Example: MySQL Enterprise Backup or Percona XtraBackup |

## **5. Full, incremental and differential backups**

Imagine that TFLCoMentor stores new attendance records every day.

Do we need to copy the entire database every time?

There are several backup strategies.

### **Full backup**

Copies the complete selected database.

```plaintext
Sunday
  |
  v
Full Backup
  |
  +-- Students
  +-- Courses
  +-- Attendance
  +-- Assessments
```

### **Incremental backup**

Copies changes made since the previous backup, whether that backup was full or incremental.

```plaintext
Sunday: Full Backup
Monday: Changes since Sunday
Tuesday: Changes since Monday
Wednesday: Changes since Tuesday
```

### **Differential backup**

Copies changes made since the last full backup.

```plaintext
Sunday: Full Backup
Monday: Changes since Sunday
Tuesday: Changes since Sunday
Wednesday: Changes since Sunday
```

| Backup type  | What it copies                 | Restore requirement                     |
| ------------ | ------------------------------ | --------------------------------------- |
| Full         | All selected data              | Full backup                             |
| Incremental  | Changes since previous backup  | Full + each required incremental backup |
| Differential | Changes since last full backup | Full + latest differential backup       |

**Mentor asks:** Which backup strategy is best?

There is no universal answer. It depends on database size, change frequency, recovery requirements, available storage and operational budget.

## **6. Practical MySQL lab: Create a logical backup**

Let's use the TFLCoMentor database from our earlier sessions.

Assume you have created:

```plaintext
TFLCoMentorDB
    |
    +-- Students
    +-- Attendance
    +-- AttendanceAudit
    +-- DailyAttendanceSummary
```

### **Step 1: Verify the database**

Open MySQL Workbench or MySQL command-line client.

```sql
SHOW DATABASES;

USE TFLCoMentorDB;

SHOW TABLES;

SELECT * FROM Students;
```

### **Step 2: Create a backup using mysqldump**

Run this command in your operating system terminal, not inside the SQL editor.

```bash
mysqldump -u root -p TFLCoMentorDB > tflcomentor_backup.sql
```

The terminal will ask for your MySQL password.

The file `tflcomentor_backup.sql` contains the logical backup.

### **Step 3: Back up a specific table**

```bash
mysqldump -u root -p TFLCoMentorDB Students > students_backup.sql
```

This creates a backup of the Students table.

### **Step 4: Back up all databases**

```bash
mysqldump -u root -p --all-databases > all_databases_backup.sql
```

This is an administrative operation. Ensure you understand which databases and server-level objects are included in your backup plan.

### **Step 5: Backup with routines and events**

For a database using stored procedures, functions and scheduled events:

```bash
mysqldump -u root -p \
  --routines \
  --events \
  --triggers \
  TFLCoMentorDB > tflcomentor_full_logical.sql
```

This includes important database objects that a data-only backup would not preserve.

Note: MySQL client options and permissions vary by version and environment. For a production backup, also plan for users, grants, configuration, binary logs and other server-level objects.

## **7. Restore a database**

A backup is useful only when you can restore it successfully.

Suppose the original database has been deleted accidentally.

### **Step 1: Create a target database**

```sql
CREATE DATABASE TFLCoMentorDB_Restore;
```

### **Step 2: Restore the backup**

Run from the operating system terminal:

```bash
mysql -u root -p TFLCoMentorDB_Restore < tflcomentor_backup.sql
```

**Important:** A dump produced with `mysqldump TFLCoMentorDB` may contain a `CREATE DATABASE` or `USE` statement only if requested with the appropriate options. For a dump without those statements, importing into the target database works as shown. If the dump contains `USE TFLCoMentorDB`, it will restore there instead. Inspect the dump or generate it with `--no-create-db` when restoring into a different target database.

### **Step 3: Verify restored data**

```sql
USE TFLCoMentorDB_Restore;

SHOW TABLES;

SELECT COUNT(*) FROM Students;

SELECT COUNT(*) FROM Attendance;
```

Compare the restored records with your expected counts.



Lab outcome

&#x20;You have created a backup and restored a database into a separate target database.



## **8. Binary logs and Point-in-Time Recovery**

Now consider a more challenging situation.

You created a full backup at midnight.

At 10:00 AM, a developer accidentally deletes important attendance records.

You do not want to restore only the midnight backup because you would lose valid changes made between midnight and the incident.

Can we restore the midnight backup and then replay the valid changes up to just before the accidental deletion?

Yes. This is the idea behind **Point-in-Time Recovery (PITR)**.

### **What are MySQL binary logs?**

Binary logs record database changes in a format that MySQL can replay.

They are commonly used for:

- Replication.
- Point-in-time recovery.
- Tracking database changes.

Conceptual flow:

```plaintext
       Full Backup
        Midnight
           |
           v
      MySQL Server
           |
           v
      Binary Logs
           |
      +----+-----+
      |          |
      v          v
   Valid      Accidental
   Changes     DELETE
      |
      v
 Restore Backup
      |
      v
 Replay Valid Changes
      |
      v
 Recovered Database
```

### **Enable binary logging**

Binary logging is generally configured in the MySQL server configuration file, not by casually enabling it through an application SQL statement.

A simplified server configuration example:

```ini
[mysqld]
log_bin=mysql-bin
server_id=1
binlog_format=ROW
```

Restart the MySQL server after making the configuration change.

Check the setting:

```sql
SHOW VARIABLES LIKE 'log_bin';
```

Inspect available binary logs:

```sql
SHOW BINARY LOGS;
```

### **Point-in-time recovery workflow**

1. Restore the latest valid full backup.
2. Identify the binary log containing the required changes.
3. Identify the time or log position immediately before the unwanted operation.
4. Replay valid binary log events up to that point.
5. Verify the recovered data before returning the system to service.

A simplified command example:

```bash
mysqlbinlog \
  --stop-datetime="2026-12-26 10:00:00" \
  mysql-bin.000001 | mysql -u root -p
```

This is illustrative. A real recovery must account for the backup's starting binary-log position, all relevant log files, time zones and transaction boundaries. The stopping time must be selected carefully so that the unwanted transaction is not replayed.

## **9. RPO and RTO: Two important business concepts**

A database engineer must understand business recovery expectations.

### **RPO – Recovery Point Objective**

How much data loss can the business tolerate?

Example:

If RPO is 15 minutes, the business aims to recover to a point no more than 15 minutes before the failure.

### **RTO – Recovery Time Objective**

How long can the business tolerate the system being unavailable?

Example:

If RTO is 2 hours, the business aims to restore the service within 2 hours.

| Concept | Business question            | Example    |
| ------- | ---------------------------- | ---------- |
| RPO     | How much data can we lose?   | 15 minutes |
| RTO     | How quickly must we recover? | 2 hours    |

**TFLCoMentor recovery example**

# **15 min**

Illustrative RPO

# **2 hrs**

Illustrative RTO

These are sample targets for a classroom exercise, not measured guarantees. Actual targets should be agreed with the business and tested.

## **10. Design a backup strategy for TFLCoMentor**

A possible learning environment strategy:

| Activity             | Suggested frequency        |
| -------------------- | -------------------------- |
| Full logical backup  | Daily                      |
| Binary log archiving | Continuously or frequently |
| Backup verification  | After each backup          |
| Restore test         | Weekly                     |
| Off-site backup copy | Daily                      |
| Recovery exercise    | Monthly                    |

A real production plan should also consider:

- Encryption of backup files.
- Restricted backup storage permissions.
- Separate credentials for backup operations.
- Retention periods.
- Protection against ransomware.
- Storage outside the production server.
- Monitoring and failure alerts.
- Recovery documentation.

**Mentor's rule:** A backup that has never been restored is only an assumption, not proven recovery capability.

## **11. TFLCoMentor backup architecture**

```plaintext
          TFLCoMentor Application
                    |
                    v
             MySQL Database
                    |
             Backup Process
                    |
          +---------+----------+
          |                    |
          v                    v
    Full Backup           Binary Logs
          |                    |
          v                    v
    Backup Storage       Log Archive
          |                    |
          +---------+----------+
                    |
                    v
             Recovery Process
                    |
                    v
           Restored Database
                    |
                    v
           Application Testing
```

The backup system should operate independently from normal application activity. A failure in the backup process must be detected rather than silently ignored.

## **12. TAP practical assignment**



Hands-on lab

**Build a TFLCoMentor Database Backup and Recovery Plan**



### **Business problem**

Transflower wants to protect student attendance, assessment and learning history against accidental deletion and database failure.

### **Student implementation tasks**

1. Create a database called `TFLCoMentorDB`.
2. Create Students, Courses, Attendance and Assessment tables.
3. Insert sample records.
4. Create a full logical backup using `mysqldump`.
5. Restore the backup into `TFLCoMentorDB_Restore`.
6. Verify restored table structures and record counts.
7. Enable binary logging in a test MySQL server.
8. Explain how point-in-time recovery works.
9. Define an RPO and RTO for the classroom scenario.
10. Document a backup schedule and recovery procedure.

### **Assessment rubric**

| Assessment area                     | Marks   |
| ----------------------------------- | ------- |
| Database setup and sample data      | 10      |
| Logical backup                      | 15      |
| Restore operation                   | 15      |
| Verification of restored data       | 10      |
| Backup strategy understanding       | 10      |
| Binary logs and PITR                | 15      |
| RPO and RTO explanation             | 10      |
| Recovery documentation              | 10      |
| Security and storage considerations | 5       |
| **Total**                           | **100** |

## **13. Mentor knowledge check**

**Test your understanding**

0 / 4 answered

**1. What is the primary purpose of a database backup?**

Improve UI design

Recover data after loss or damage

Increase the number of users

Replace database indexes

**2. Which MySQL utility is commonly used for logical backups?**

mysqladmin

mysqldump

mysqlshow

mysqlimport

**3. What does RPO measure?**

Maximum acceptable data loss

Maximum number of database tables

Database response time

Number of backup files

**4. What is the purpose of MySQL binary logs in recovery?**

Store CSS files

Record database changes for replay

Create React components

Replace user permissions

Submit answers

## **14. Mentor's closing message**

Students, imagine spending six months building a product and then losing all its data because nobody planned recovery.

The problem is not just technical. It is a business failure.

Software engineering is not complete when the application works. We must also ask:

- What happens when the server fails?
- What happens when a developer deletes data?
- Can we restore the last valid state?
- How quickly can we recover?
- Have we tested the process?

**Build the application. Protect its data. Prove that it can recover.**

## **15. Next TAP learning milestone**

**Database Capability – 12: Database Performance Optimization and Query Tuning**

Upcoming topics:

- Understanding slow SQL queries.
- MySQL EXPLAIN and EXPLAIN ANALYZE.
- Index selection and composite indexes.
- Query execution plans.
- Avoiding full table scans.
- Join optimization.
- Pagination and large datasets.
- Connection pooling.
- Database performance monitoring.

**Business question for the next session:**

*"What happens when TFLCoMentor grows from 40 students to 4,000 students? Will our attendance queries and dashboards still respond quickly?"*

That question takes us from database reliability to database performance engineering.