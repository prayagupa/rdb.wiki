
- https://stackoverflow.com/a/59205105/432903
- https://www.postgresql.org/docs/current/sql-vacuum.html
- https://stackoverflow.com/a/39589871/432903
- https://stackoverflow.com/a/16649772/432903
- https://aws.amazon.com/premiumsupport/knowledge-center/redshift-vacuum-performance/

vaccum data
---

```sql
select trim(pgdb.datname) as Database,
    trim(a.name) as Table,  ((b.mbytes/part.total::decimal)*100)::decimal(5,2) as pct_of_total, b.mbytes, b.unsorted_mbytes
    from stv_tbl_perm a
    join pg_database as pgdb on pgdb.oid = a.db_id
    join (select tbl, sum(decode(unsorted, 1, 1, 0)) as unsorted_mbytes, count(*) as mbytes
    from stv_blocklist group by tbl) b on a.id=b.tbl
    join ( select sum(capacity) as  total
      from stv_partitions where part_begin=0 ) as part on 1=1
    where a.slice=0
    order by 3 desc, db_id, name;
```

```SQL
select * from svv_vacuum_progress;
```

```SQL
SELECT schema, 
table_id, 
"table", 
diststyle, 
sortkey1, 
sortkey_num, 
unsorted, 
tbl_rows, estimated_visible_rows, stats_off 
FROM svv_table_info;

public | 4333001 | prayag_test_events | KEY(user_key) | date_modified | 3 | 100.00 | 71850 | 71838

```

```SQL
SELECT table_id, status, rows, sortedrows, blocks, eventtime
FROM stl_vacuum;



109643 | [VacuumBG] Started Delete Only | 4 | 0 | 9 | 2022-12-09 00:16:23.179951
```

```SQL
select *,
datediff(s,txn_start,getdate())/86400||' days '||datediff(s,txn_start,getdate())%86400/3600||' hrs '||datediff(s,txn_start,getdate())%3600/60||' mins '||datediff(s,txn_start,getdate())%60||' secs' duration 
from svv_transactions 
where lockable_object_type='transactionid' and  pid<>pg_backend_pid() 
order by 3;
```

- https://docs.aws.amazon.com/redshift/latest/dg/c_redshift_system_overview.html
- https://aws.amazon.com/premiumsupport/knowledge-center/redshift-vacuum-performance/
- https://docs.aws.amazon.com/redshift/latest/dg/c_loading-data-best-practices.html
- https://docs.aws.amazon.com/redshift/latest/dg/t_Analyzing_tables.html
- https://docs.aws.amazon.com/redshift/latest/dg/t_Reclaiming_storage_space202.html
- https://stackoverflow.com/a/39950523/432903
- https://stackoverflow.com/a/25998765/432903
