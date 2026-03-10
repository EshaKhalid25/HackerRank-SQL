# Interviews

## Problem

Samantha interviews many candidates from different colleges using coding challenges and contests. Write a query to print the `contest_id`, `hacker_id`, `name`, and the sums of `total_submissions`, `total_accepted_submissions`, `total_views`, and `total_unique_views` for each contest sorted by `contest_id`. Exclude the contest from the result if all four sums are $0$.

**Note:** A specific contest can be used to screen candidates at more than one college, but each college only holds $1$ screening contest.

**Input Format**

The following tables hold interview data:

* **Contests:**
| Column     | Type    |
| :--------- | :------ |
| contest_id | Integer |
| hacker_id  | Integer |
| name       | String  |

* **Colleges:**
| Column     | Type    |
| :--------- | :------ |
| college_id | Integer |
| contest_id | Integer |

* **Challenges:**
| Column       | Type    |
| :----------- | :------ |
| challenge_id | Integer |
| college_id   | Integer |

* **View_Stats:**
| Column             | Type    |
| :----------------- | :------ |
| challenge_id       | Integer |
| total_views        | Integer |
| total_unique_views | Integer |

* **Submission_Stats:**
| Column                     | Type    |
| :------------------------- | :------ |
| challenge_id               | Integer |
| total_submissions          | Integer |
| total_accepted_submissions | Integer |

## Solution (MySQL)

```sql
SELECT 
    con.contest_id, 
    con.hacker_id, 
    con.name, 
    SUM(sg.total_submissions), 
    SUM(sg.total_accepted_submissions), 
    SUM(vg.total_views), 
    SUM(vg.total_unique_views)
FROM Contests con
JOIN Colleges col ON con.contest_id = col.contest_id
JOIN Challenges cha ON col.college_id = cha.college_id
LEFT JOIN (
    SELECT challenge_id, 
           SUM(total_submissions) AS total_submissions, 
           SUM(total_accepted_submissions) AS total_accepted_submissions
    FROM Submission_Stats
    GROUP BY challenge_id
) sg ON cha.challenge_id = sg.challenge_id
LEFT JOIN (
    SELECT challenge_id, 
           SUM(total_views) AS total_views, 
           SUM(total_unique_views) AS total_unique_views
    FROM View_Stats
    GROUP BY challenge_id
) vg ON cha.challenge_id = vg.challenge_id
GROUP BY con.contest_id, con.hacker_id, con.name
HAVING (SUM(sg.total_submissions) + 
        SUM(sg.total_accepted_submissions) + 
        SUM(vg.total_views) + 
        SUM(vg.total_unique_views)) > 0
ORDER BY con.contest_id;
```
