# African Cities

## Problem

Given the **CITY** and **COUNTRY** tables, query the names of all cities where the CONTINENT is 'Africa'.

**Note:** `CITY.CountryCode` and `COUNTRY.Code` are matching key columns.

**Input Format**

The **CITY** and **COUNTRY** tables are described as follows:

* **CITY:**
| Column        | Type   |
| :------------ | :----- |
| ID            | Number |
| NAME          | String |
| COUNTRYCODE   | String |
| DISTRICT      | String |
| POPULATION    | Number |

* **COUNTRY:**
| Column         | Type         |
| :------------- | :----------- |
| CODE           | String       |
| NAME           | String       |
| CONTINENT      | String       |
| REGION         | String       |
| SURFACEAREA    | Number       |
| INDEPYEAR      | String       |
| POPULATION     | Number       |
| LIFEEXPECTANCY | VARCHAR2(4)  |
| GNP            | Number       |
| GNPOLD         | VARCHAR2(9)  |
| LOCALNAME      | VARCHAR2(44) |
| GOVERNMENTFORM | VARCHAR2(44) |
| HEADOFSTATE    | VARCHAR2(32) |
| CAPITAL        | VARCHAR2(4)  |
| CODE2          | VARCHAR2(2)  |

## Solution (MySQL)

```sql
SELECT CITY.Name
FROM CITY
JOIN COUNTRY ON CITY.COUNTRYCODE = COUNTRY.CODE
WHERE COUNTRY.CONTINENT = 'Africa';
```
