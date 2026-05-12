# sql-joins-security-investigation-lab


# SQL Joins Security Investigation Lab

## Scenario
In this lab, I investigated a simulated security incident by querying organizational databases containing employee, machine, and login attempt information.

The objective was to identify:
- Which employees were assigned to which machines
- Machines without assigned employees
- Employees without assigned machines
- Login attempts made by employees

## Skills Practiced
- INNER JOIN
- LEFT JOIN
- RIGHT JOIN
- Relational database analysis
- Security-focused data investigation

## Tasks Completed

### Task 1 — Match Employees to Machines
Used an INNER JOIN to connect the `employees` and `machines` tables through the `device_id` column.

```sql
SELECT *
FROM machines
INNER JOIN employees
ON machines.device_id = employees.device_id;
```

### Task 2 — Return More Data

#### LEFT JOIN
Retrieved all machines and matching employee records.

```sql
SELECT *
FROM machines
LEFT JOIN employees
ON machines.device_id = employees.device_id;
```

#### RIGHT JOIN
Retrieved all employees and any machines assigned to them.

```sql
SELECT *
FROM machines
RIGHT JOIN employees
ON machines.device_id = employees.device_id;
```

### Task 3 — Retrieve Login Attempt Data
Used an INNER JOIN to connect employee records with login attempt data through the `username` column.

```sql
SELECT *
FROM employees
INNER JOIN log_in_attempts
ON employees.username = log_in_attempts.username;
```

## What I Learned
This lab improved my understanding of SQL joins and how databases can be used during cybersecurity investigations to correlate users, devices, and login activity.

## Tools Used
- SQL
- Relational Databases
- Database Querying

## Author
Maaz Khan
