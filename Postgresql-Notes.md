
- timestamp: without timezone.(8 bytes)
- timestamptz: with timezone.(8 bytes)  DEFAULT (NOW() AT TIME ZONE 'UTC')

PostgreSQL stores the timestamptz in UTC value. 

- When you insert a value into a timestamptz column, PostgreSQL converts the timestamptz value into a UTC value and stores the UTC value in the table.
- When you query timestamptz from the database, PostgreSQL converts the UTC value back to the time value of the timezone set by the database server, the user, or the current database connection.


## ON CONFLICT
 - do nothing with the new record 
 - update the old record with the values from new record on certain columns

```sql 
INSERT INTO distributors (did, dname)  
    VALUES (5, 'Gizmo Transglobal'), (6, 'Associated Computing, Inc')  
    ON CONFLICT (did) DO UPDATE SET dname = EXCLUDED.dname;  
```
### useful scenraios
- where the uniqe(username, otp) constraint, just update the creation and expiration time