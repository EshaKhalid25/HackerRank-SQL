# Ollivander's Inventory

## Problem

Write a query to print the `id`, `age`, `coins_needed`, and `power` of the wands that Ron's interested in — i.e., wands that are **not evil** and have the **minimum coins needed** for each combination of age and power. Sort results in order of **descending power**; if more than one wand has same power, sort by **descending age**.

**Input Format**

* **Wands:**
| Column       | Type    |
| :----------- | :------ |
| id           | Integer |
| code         | Integer |
| coins_needed | Integer |
| power        | Integer |

* **Wands_Property:**
| Column  | Type    |
| :------ | :------ |
| code    | Integer |
| age     | Integer |
| is_evil | Integer |

## Solution (MySQL)

```sql
SELECT W.id, WP.age, W.coins_needed, W.power
FROM Wands W
JOIN Wands_Property WP ON W.code = WP.code
WHERE WP.is_evil = 0 
  AND W.coins_needed = (
      SELECT MIN(W1.coins_needed)
      FROM Wands W1
      JOIN Wands_Property WP1 ON W1.code = WP1.code
      WHERE W1.power = W.power AND WP1.age = WP.age
  )
ORDER BY W.power DESC, WP.age DESC;
```
