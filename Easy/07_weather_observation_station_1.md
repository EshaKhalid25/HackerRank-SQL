# Weather Observation Station 1

## Problem

Query a list of **CITY** and **STATE** from the **STATION** table.

The **STATION** table is described as follows:

| Field         | Type         |
|---------------|--------------|
| ID            | NUMBER       |
| CITY          | VARCHAR2(21) |
| STATE         | VARCHAR2(2)  |
| LAT_N         | NUMBER       |
| LONG_W        | NUMBER       |

where **LAT_N** is the northern latitude and **LONG_W** is the western longitude.

## Solution (MySQL)

```sql
SELECT City, State FROM STATION;
```
