These commands are typically used by database administrators (DBAs) to manage users, permissions, and roles in the database.

## Create a New User
```sql
ALTER SESSION SET CONTAINER = FREEPDB1;

CREATE USER "zhamri" IDENTIFIED BY "zhamri123";
```

## Grant Privileges to a User
1. Grant System Privileges (e.g., creating tables, sessions):
```sql
GRANT CREATE SESSION TO "zhamri"; -- Allows user to log in
GRANT CREATE TABLE TO "zhamri";   -- Allows user to create tables
```

2. Grant Object Privileges (e.g., access to specific tables):
```sql
GRANT SELECT, INSERT, UPDATE ON "d1_student_realtime" TO "zhamri";
```

3. Grant Role (e.g., DBA role for full privileges):
```sql
GRANT DBA TO "zhamri";
```

## Change a User’s Password
```sql
ALTER USER "zhamri" IDENTIFIED BY new_password;
```

## Lock or Unlock a User Account
1. Lock a user account to prevent login:
```sql
ALTER USER username ACCOUNT LOCK;
```
2. Unlock a user account to allow login:
```sql
ALTER USER username ACCOUNT UNLOCK;
```

## Drop (Delete) a User
Delete a user and all associated objects:
```sql
DROP USER username CASCADE;
```

Drop a user who is currently connected
```sql
SELECT sid, serial# 
FROM v$session 
WHERE username = 'ZHAMRI';


ALTER SYSTEM KILL SESSION 'sid,serial#';

## example
ALTER SYSTEM KILL SESSION '196,63300';

DROP USER ZHAMRI CASCADE;
```


## View All Users
List all users you have access to:
```sql
SELECT username FROM all_users;
```

List all users (requires DBA privileges):
```sql
SELECT username FROM dba_users;
```

## Check the Current User
```sql
SELECT USER FROM dual;
```

## Check User Privileges
List system privileges:
```sql
SELECT * FROM user_sys_privs WHERE username = 'USERNAME';
```

List object privileges:
```sql
SELECT * FROM user_tab_privs WHERE grantee = 'USERNAME';
```


## Revoke Privileges from a User
```sql
REVOKE privilege FROM username;

REVOKE CREATE TABLE FROM username;
```