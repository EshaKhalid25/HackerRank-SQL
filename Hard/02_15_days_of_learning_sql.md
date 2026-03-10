# 15 Days of Learning SQL

## Problem

Julia conducted a **15 days of learning SQL** contest from **March 01, 2016** to **March 15, 2016**.

Write a query to print:
1. The total number of **unique hackers** who made **at least 1 submission each day** starting from the first day of the contest.
2. The `hacker_id` and `name` of the hacker who made the **maximum number of submissions** each day. If more than one hacker has the same maximum, print the **lowest hacker_id**.

Print this information for each day of the contest, **sorted by date**.

**Input Format**

* **Hackers:**
| Column    | Type    |
| :-------- | :------ |
| hacker_id | Integer |
| name      | String  |

* **Submissions:**
| Column          | Type    |
| :-------------- | :------ |
| submission_date | Date    |
| submission_id   | Integer |
| hacker_id       | Integer |
| score           | Integer |

## Solution (MySQL)

```sql
SELECT 
    s1.submission_date,
    (
        -- Count unique hackers who submitted every day from start up to this date
        SELECT COUNT(DISTINCT s2.hacker_id)
        FROM Submissions s2
        WHERE s2.submission_date = s1.submission_date
        AND (
            SELECT COUNT(DISTINCT s3.submission_date)
            FROM Submissions s3
            WHERE s3.hacker_id = s2.hacker_id
            AND s3.submission_date < s1.submission_date
        ) = DATEDIFF(s1.submission_date, '2016-03-01')
    ),
    (
        -- Find hacker with most submissions today (lowest hacker_id as tiebreaker)
        SELECT s4.hacker_id
        FROM Submissions s4
        WHERE s4.submission_date = s1.submission_date
        GROUP BY s4.hacker_id
        ORDER BY COUNT(s4.submission_id) DESC, s4.hacker_id ASC
        LIMIT 1
    ) AS top_hacker_id,
    (
        -- Get the name of the top hacker
        SELECT h.name 
        FROM Hackers h 
        WHERE h.hacker_id = top_hacker_id
    )
FROM (SELECT DISTINCT submission_date FROM Submissions) s1
ORDER BY s1.submission_date;
```
