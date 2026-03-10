# Draw The Triangle 1

## Problem

P(R) represents a pattern drawn by Julia in R rows. The following pattern represents P(5):

```text
* * * * * 
* * * * 
* * * 
* * 
* 
```

Write a query to print the pattern P(20).

## Solution (MySQL)

```sql
SET @temp = 21;
SELECT REPEAT('* ', @temp := @temp - 1)
FROM information_schema.tables
WHERE @temp > 0;
```
