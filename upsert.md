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


Pg
--

```SQL
INSERT INTO visiting_user(user_name)
SELECT ('upaupaupa')
WHERE NOT EXISTS (SELECT user_name from visiting_user where user_name='upaupaupa');
```

```SQL
-- session1
BEGIN;
UPDATE visiting_user SET user_name = 'new username' WHERE user_id = 1;
COMMIT;
-- one row is returned

--session2
SELECT user_id FROM visiting_user WHERE user_id = 1 FOR UPDATE;
-- hangs

-- 
TRUNCATE visiting_user;
INSERT INTO visiting_user VALUES ('upaupaupa');


-- session1
BEGIN;
 
DELETE FROM visiting_user WHERE user_id = 2;

INSERT INTO visiting_user VALUES (1, 'upaupaupa');
COMMIT;


-- session2
SELECT user_id FROM visiting_user
WHERE user_name = 'upaupaupa'
FOR UPDATE;  
-- hangs
-- no row is returned
```

