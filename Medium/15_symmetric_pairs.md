# Symmetric Pairs

## Problem

You are given a table, **Functions**, containing two columns: `X` and `Y`.

Two pairs $(X_1, Y_1)$ and $(X_2, Y_2)$ are said to be symmetric pairs if $X_1 = Y_2$ and $X_2 = Y_1$.

Write a query to output all such symmetric pairs in ascending order by the value of `X`. List the rows such that $X_1 \le Y_1$.

**Input Format**

| Column | Type    |
| :----- | :------ |
| X      | Integer |
| Y      | Integer |

## Solution (MySQL)

```sql
SELECT F1.X, F1.Y
FROM Functions F1
JOIN Functions F2 ON F1.X = F2.Y AND F1.Y = F2.X
GROUP BY F1.X, F1.Y
HAVING 
    (F1.X < F1.Y) 
    OR 
    (F1.X = F1.Y AND COUNT(*) > 1)
ORDER BY F1.X;
```
