# Challenges

## Problem

Write a query to print the `hacker_id`, `name`, and the total number of challenges created by each student. Sort results by total challenges in **descending order**. If more than one student created the same number of challenges, sort by `hacker_id`. If more than one student created the same number of challenges **and** that count is **less than** the maximum number of challenges created, exclude those students from the result.

**Input Format**

* **Hackers:**
| Column    | Type    |
| :-------- | :------ |
| hacker_id | Integer |
| name      | String  |

* **Challenges:**
| Column       | Type    |
| :----------- | :------ |
| challenge_id | Integer |
| hacker_id    | Integer |

## Solution (MySQL)

```sql
WITH Counter AS (
    SELECT h.hacker_id, h.name, COUNT(c.challenge_id) AS cnt
    FROM Hackers h
    JOIN Challenges c ON h.hacker_id = c.hacker_id
    GROUP BY h.hacker_id, h.name
)
SELECT hacker_id, name, cnt
FROM Counter
WHERE cnt = (SELECT MAX(cnt) FROM Counter)
OR cnt IN (
    SELECT cnt
    FROM Counter
    GROUP BY cnt
    HAVING COUNT(cnt) = 1
)
ORDER BY cnt DESC, hacker_id;
```
