Redshift
--

```SQL
select * from stv_recents where status='Running';

select * from stl_query where pid in (select pid from stv_recents where status='Running')
```

```SQL
select * from stv_locks;
```