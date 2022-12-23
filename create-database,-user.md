```SQL
-- postgres
GRANT ALL PRIVILEGES ON ALL TABLES IN SCHEMA public TO museum_user;
GRANT USAGE, SELECT ON ALL SEQUENCES IN SCHEMA public TO museum_user;
```

```
$ locale
LANG="en_US.UTF-8"
LC_COLLATE="en_US.UTF-8"
LC_CTYPE="en_US.UTF-8"
LC_MESSAGES="en_US.UTF-8"
LC_MONETARY="en_US.UTF-8"
LC_NUMERIC="en_US.UTF-8"
LC_TIME="en_US.UTF-8"
LC_ALL=
```

```SQL
-- Redshift
-- https://docs.aws.amazon.com/redshift/latest/dg/r_SVV_TABLE_INFO.html
SELECT * FROM PG_TABLE_DEF;
```