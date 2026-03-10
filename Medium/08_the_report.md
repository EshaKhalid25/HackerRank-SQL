# The Report

## Problem

You are given two tables: **Students** and **Grades**.

Ketty gives Eve a task to generate a report containing three columns: **Name**, **Grade** and **Mark**. Ketty doesn't want the NAMES of those students who received a grade lower than 8. The report must be in descending order by grade. If there is more than one student with the same grade (8-10), order those particular students by their name alphabetically. If the grade is lower than 8, use `"NULL"` as their name and list them by their grades in descending order. If there is more than one student with the same grade (1-7), order those particular students by their marks in ascending order.

**Input Format**

* **Students:**
| Column | Type    |
| :----- | :------ |
| ID     | Integer |
| Name   | String  |
| Marks  | Integer |

* **Grades:**
| Column   | Type    |
| :------- | :------ |
| Grade    | Integer |
| Min_Mark | Integer |
| Max_Mark | Integer |

The **Grades** table contains the following data: Grade 1 = 0-9, Grade 2 = 10-19, ..., Grade 8 = 70-79, Grade 9 = 80-89, Grade 10 = 90-100.

## Solution (MySQL)

```sql
SELECT
    CASE WHEN G.Grade >= 8 THEN S.Name ELSE 'NULL' END AS Student_Name,
    G.Grade,
    S.Marks
FROM Students S
JOIN Grades G ON S.Marks BETWEEN G.Min_Mark AND G.Max_Mark
ORDER BY
    G.Grade DESC,
    CASE WHEN G.Grade >= 8 THEN S.Name END ASC,
    CASE WHEN G.Grade < 8 THEN S.Marks END ASC;
```
