# Weather Observation Station 7

## Problem

Query the list of **CITY** names ending with vowels (a, e, i, o, u) from **STATION**. Your result cannot contain duplicates.

**Input Format**

The **STATION** table is described as follows:

| Field         | Type         |
|---------------|--------------|
| ID            | NUMBER       |
| CITY          | VARCHAR2(21) |
| STATE         | VARCHAR2(2)  |
| LAT_N         | NUMBER       |
| LONG_W        | NUMBER       |

## Solution (MySQL)

```sql
SELECT DISTINCT City FROM STATION WHERE City LIKE '%a' OR City LIKE '%e' OR City LIKE '%i' OR City LIKE '%o' OR City LIKE '%u';
```
