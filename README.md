# sql-murder-mystery-investigation

## Project Overview

This repository contains my complete solution to the famous **SQL Murder Mystery** challenge.

Unlike simply searching for the solution online, I solved the mystery by understanding the database schema, analyzing witness statements, translating every clue into SQL queries, and narrowing down the suspects through logical reasoning.

The objective was not only to find the murderer but to demonstrate real-world SQL investigation techniques similar to those used by Data Analysts and Data Engineers.

---

# Skills Demonstrated

- SQL Query Writing
- Relational Database Analysis
- Schema Exploration
- Multi-table JOINs
- Pattern Matching (LIKE)
- Filtering
- Analytical Thinking
- Problem Solving
- Data Investigation

---

# Database Schema Understanding

Before writing any query, I explored the database schema to understand how tables were related.

Important tables used during the investigation:

| Table | Purpose |
|--------|----------|
| crime_scene_report | Details of the murder |
| person | Information about every person |
| interview | Witness interviews |
| get_fit_now_member | Gym members |
| get_fit_now_check_in | Gym attendance |
| drivers_license | Driver license information |

Understanding relationships between these tables helped determine which JOINs were required later in the investigation.

---

# Investigation Process

---

## Step 1 — Find the Crime Report

### Objective

Locate the murder that occurred in SQL City.

### Query

```sql
SELECT *
FROM crime_scene_report
WHERE date = 20180115
AND city = 'SQL City'
AND type = 'murder';
```

### Result

The report revealed two important witnesses.

- One witness lives on Northwestern Dr.
- Another witness named Annabel lives on Franklin Ave.

### Thinking

Instead of searching for the murderer immediately, the investigation should begin by collecting witness information.

This follows the same workflow as real-world data analysis:

Problem → Gather Evidence → Filter Candidates.

---

# Step 2 — Locate the Witnesses

### Query

```sql
SELECT *
FROM person
WHERE address_street_name='Northwestern Dr'
ORDER BY address_number DESC;
```

The last house on Northwestern Drive identified the first witness.

---

### Query

```sql
SELECT *
FROM person
WHERE name LIKE 'Annabel%'
AND address_street_name='Franklin Ave';
```

This located the second witness.

---

# Step 3 — Read Witness Interviews

### Query

```sql
SELECT *
FROM interview
WHERE person_id IN (...);
```

### Information Collected

The witnesses provided several clues.

- Killer visited Get Fit Now Gym.
- Gym membership started with **48Z**.
- Membership was **Gold**.
- Visited gym on **2018-01-09**.
- Car plate included **H42W**.

### Thinking

At this point, no suspect had been identified.

Instead, each clue was converted into SQL conditions that could later be combined.

---

# Step 4 — Search Gym Records

### Query

```sql
SELECT *
FROM get_fit_now_check_in
WHERE check_in_date = '20180109'
AND membership_id LIKE '48Z%';
```

### Thinking

The witness specified:

- exact date
- membership prefix

This significantly reduced the search space.

---

# Step 5 — Find Gold Members

### Query

```sql
SELECT *
FROM get_fit_now_member
WHERE membership_status='gold'
AND id LIKE '48Z%';
```

### Thinking

Not every member with prefix 48Z was valid.

Only Gold members satisfied the witness statement.

---

# Step 6 — Join Multiple Tables

At this stage, information was distributed across different tables.

Relationship followed:

```
Check In
↓

Gym Member
↓

Person
↓

Driver License
```

### Query

```sql
SELECT
    p.id,
    p.name,
    gc.check_in_date,
    gc.check_in_time,
    m.id,
    m.membership_status,
    d.plate_number
FROM get_fit_now_check_in gc
JOIN get_fit_now_member m
ON gc.membership_id=m.id
JOIN person p
ON m.person_id=p.id
JOIN drivers_license d
ON p.license_id=d.id
WHERE gc.check_in_date='20180109'
AND m.membership_status='gold'
AND m.id LIKE '48Z%'
AND d.plate_number LIKE '%H42W%';
```

### Thinking

This was the most important step.

Instead of checking every table separately, I connected all related tables using JOINs and applied every clue together.

The query reduced hundreds of records to only the matching suspect.

---

# Step 7 — Identify the Murderer

After combining all clues, the remaining suspect matched every witness statement.

The murderer was identified successfully.

---

# SQL Concepts Used

- SELECT
- WHERE
- LIKE
- ORDER BY
- INNER JOIN
- Multiple JOINs
- Table Relationships
- Aliasing
- Logical Operators

---

# Key Learning

This challenge demonstrated that SQL is much more than writing SELECT statements.

The real skill lies in:

- understanding schemas,
- translating business requirements into SQL,
- combining multiple clues,
- progressively reducing datasets,
- and using logical reasoning to arrive at the correct answer.

The investigation closely resembles real-world analytical workflows used in Data Engineering and Data Analytics.

---

# Final Thoughts

One of the biggest takeaways from this project was learning how to think like an analyst rather than simply writing SQL queries.

Every clue had to be interpreted, translated into SQL logic, and combined with previous findings until only one valid suspect remained.

This project strengthened my understanding of relational databases, JOIN operations, and investigative SQL techniques.
