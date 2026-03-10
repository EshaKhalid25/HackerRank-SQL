# Weather Observation Station 11

## Problem

Query the list of **CITY** names from **STATION** that either do not start with vowels or do not end with vowels. Your result cannot contain duplicates.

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
SELECT DISTINCT City FROM STATION WHERE (City NOT LIKE 'a%' AND City NOT LIKE 'e%' AND City NOT LIKE 'i%' AND City NOT LIKE 'o%' AND City NOT LIKE 'u%') OR (City NOT LIKE '%a' AND City NOT LIKE '%e' AND City NOT LIKE '%i' AND City NOT LIKE '%o' AND City NOT LIKE '%u');
```
