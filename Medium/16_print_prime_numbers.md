# Print Prime Numbers

## Problem

Write a query to print all prime numbers less than or equal to **1000**. Print your result on a single line, and use the ampersand (`&`) character as your separator (instead of a space).

For example, the output for all prime numbers ≤ 10 would be:

```
2&3&5&7
```

## Solution (MySQL)

```sql
SET group_concat_max_len = 5000;

WITH RECURSIVE numbers AS (
    SELECT 2 AS n
    UNION ALL
    SELECT n + 1 FROM numbers WHERE n < 1000
)
SELECT GROUP_CONCAT(n1.n SEPARATOR '&')
FROM numbers n1
WHERE NOT EXISTS (
    SELECT 1
    FROM (SELECT n AS n2 FROM numbers) AS sub
    WHERE sub.n2 < n1.n
    AND n1.n % sub.n2 = 0
);
```
