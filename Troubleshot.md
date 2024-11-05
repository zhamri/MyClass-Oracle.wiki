```sql
show PDBS;

ALTER PLUGGABLE DATABASE FREEPDB1 OPEN; ## jika status mounted



sudo docker exec -it oracle-free bash

lsnrctl status

sqlplus sys/abc123 as sysdba

sqlplus / as sysdba
ALTER USER sys IDENTIFIED BY "newpassword";

sqlplus sys/newpassword@//localhost:1521/freepdb1 as sysdba



vi $ORACLE_HOME/network/admin/listener.ora

ifconfig

telnet 100.20.100.30 1521



sqlplus sys/newpassword@//100.20.100.30:1521/freepdb1 as sysdba
```