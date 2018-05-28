timestamp substract some minutes
```sql
SELECT DATEADD(minute, -15, '2000-01-01 08:30:00'); 
```
```sql
select now() - cast('2 minute' as interval)
```
https://stackoverflow.com/questions/2309028/subtract-minute-from-datetime-in-sql-server-2005