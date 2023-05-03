```sql
SELECT * FROM `ads_timeline` 
WHERE date(event_date)>= DATE_SUB(current_date(), INTERVAL 14 DAY)
AND user_id='1234';
```