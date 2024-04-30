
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


## Character Types [.](https://www.postgresql.org/docs/current/datatype-character.html)

Type       |     info
--         |      --
char(n)    |   fixed-length, blank-padded
varchar(n) |   variable-length with limit

- trying to store a string with more than 'n' characters, will throw error, unless the excess characters are all spaces, in which case they gets truncated
- if one explicitly casts a value to varchar(n) or char(n), then an over-length value will be truncated to n characters without raising an error
- If the string to be stored is shorter than the declared length, values of type character will  
    be space-padded; values of type character varying will simply store the shorter string.
- `text` is PostgreSQL's native string data type, in that most built-in functions operating on strings are declared to take or return text not `charvar`
- if specified, the length n must be greater than zero and cannot exceed 10,485,760(10MiB).
- to store long strings with no specific upper limit, use `text` or `character varying` without a length specifier
- the longest possible character string that can be stored is about 1 GB.



# Tips 
When inserting a lot of data at the same time, consider using the [COPY](https://www.postgresql.org/docs/current/sql-copy.html) command.
It is not as flexible as the INSERT command, but is more efficient. Refer to Section 14.4 for more information on improving bulk loading performance.
