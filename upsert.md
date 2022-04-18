Upsert
--------

bq
--
- https://hevodata.com/learn/bigquery-upsert/

```python
sql_to_merge = """
MERGE INTO `pro1.ad_creative` T
USING `pro1.ad_creative_temp` S
ON T.id = S.id
WHEN MATCHED THEN
	UPDATE SET 
    ad_id = S.ad_id,
    ad_type = S.ad_type,
    status = S.status,
    modified_date = S.modified_date
WHEN NOT MATCHED THEN
	INSERT (id, ad_id, name, ad_type, status, created_date, modified_date)
    VALUES(S.id, S.ad_id, S.name, S.ad_type, S.status, S.created_date, S.modified_date);"""
```

