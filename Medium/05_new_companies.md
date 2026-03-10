# New Companies

## Problem

Amber's conglomerate corporation just acquired some new companies. Each of the companies follows this hierarchy: 

`[Founder]` -> `[Lead Manager]` -> `[Senior Manager]` -> `[Manager]` -> `[Employee]`

Given the table schemas below, write a query to print the company_code, founder name, total number of lead managers, total number of senior managers, total number of managers, and total number of employees. Order your output by ascending company_code.

**Note:**
* The tables may contain duplicate records.
* The company_code is string, so the sorting should not be numeric. For example, if the company_codes are C_1, C_2, and C_10, then the ascending company_codes will be C_1, C_10, and C_2.

**Input Format**

The following tables contain company data:

* **Company:**
| Column        | Type   |
| ------------- | ------ |
| company_code  | String |
| founder       | String |

* **Lead_Manager:**
| Column            | Type   |
| :---------------- | :----- |
| lead_manager_code | String |
| company_code      | String |

* **Senior_Manager:**
| Column              | Type   |
| :------------------ | :----- |
| senior_manager_code | String |
| lead_manager_code   | String |
| company_code        | String |

* **Manager:**
| Column              | Type   |
| :------------------ | :----- |
| manager_code        | String |
| senior_manager_code | String |
| lead_manager_code   | String |
| company_code        | String |

* **Employee:**
| Column              | Type   |
| :------------------ | :----- |
| employee_code       | String |
| manager_code        | String |
| senior_manager_code | String |
| lead_manager_code   | String |
| company_code        | String |

## Solution (MySQL)

```sql
SELECT 
    C.company_code, 
    C.founder, 
    COUNT(DISTINCT LM.lead_manager_code), 
    COUNT(DISTINCT SM.senior_manager_code), 
    COUNT(DISTINCT M.manager_code), 
    COUNT(DISTINCT E.employee_code)
FROM Company C, Lead_Manager LM, Senior_Manager SM, Manager M, Employee E
WHERE C.company_code = LM.company_code 
  AND LM.company_code = SM.company_code 
  AND SM.company_code = M.company_code 
  AND M.company_code = E.company_code
GROUP BY C.company_code, C.founder
ORDER BY C.company_code;
```
