# Top Competitors

## Problem

Write a query to print the respective `hacker_id` and `name` of hackers who achieved full scores for **more than one challenge**. Order your output in descending order by the total number of challenges in which the hacker earned a full score. If more than one hacker received full scores in the same number of challenges, sort them by ascending `hacker_id`.

**Input Format**

* **Hackers:**
| Column    | Type    |
| :-------- | :------ |
| hacker_id | Integer |
| name      | String  |

* **Difficulty:**
| Column           | Type    |
| :--------------- | :------ |
| difficulty_level | Integer |
| score            | Integer |

* **Challenges:**
| Column           | Type    |
| :--------------- | :------ |
| challenge_id     | Integer |
| hacker_id        | Integer |
| difficulty_level | Integer |

* **Submissions:**
| Column        | Type    |
| :------------ | :------ |
| submission_id | Integer |
| hacker_id     | Integer |
| challenge_id  | Integer |
| score         | Integer |

## Solution (MySQL)

```sql
SELECT H.hacker_id, H.name
FROM Submissions S
JOIN Hackers H ON S.hacker_id = H.hacker_id
JOIN Challenges C ON S.challenge_id = C.challenge_id
JOIN Difficulty D ON C.difficulty_level = D.difficulty_level
WHERE S.score = D.score
GROUP BY H.hacker_id, H.name
HAVING COUNT(S.challenge_id) > 1
ORDER BY COUNT(S.challenge_id) DESC, H.hacker_id ASC;
```
