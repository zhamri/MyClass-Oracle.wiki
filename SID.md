## To find the SID of your Oracle database
Log in as a user with DBA privileges (such as SYS or SYSTEM).
```sql
SELECT instance_name AS SID FROM v$instance;
```

## Grant Access to v$instance
Log in as a user with DBA privileges (such as SYS or SYSTEM).
```sql
GRANT SELECT ON v_$instance TO "zhamri";
```