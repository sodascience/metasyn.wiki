In disclosure control:
- Watch out with long data: the unit of analysis should be micro-aggregated over. Example: monthly income data per person in the following way

| person_id | yearmonth | income |
| :-------- | :-------- | :----- |
| 1 | 202501 | 10000 |
| 1 | 202502 | 10000 |
| 1 | 202503 | 10000 |
| 1 | 202504 | 10000 |
| 1 | 202505 | 10000 |
| 1 | 202506 | 10000 |
| 2 | 202501 | 3000 |
| 2 | 202502 | 3000 |
| 2 | 202503 | 4000 |
| 2 | 202504 | 4000 |
| 2 | 202505 | 4400 |
| 2 | 202506 | 4400 |

Now you need to micro-aggregate over 6*11 rows to have at least 11 units of analysis per micro-aggregation.