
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


## Schemas


### Use Cases
- To allow many users to use one database without interfering with each other
- To organize database objects into logical groups to make them more manageable.
- Third-party applications can be put into separate schemas so they do not collide with the names of other objects



The first schema named in the search path is called the current schema. Aside
from being the first schema searched, it is also the schema in which new tables
will be created if the CREATE TABLE command does not specify a schema name

```sql
SHOW search_path;
```

```
 search_path
--------------
 "$user", public
```

```
SET search_path TO myschema,public;
```

Every DB contains the `pg_catalog schema` and `information_schema`, which are implicitly queried, 
when the schema name not given in the query

avoid using pg_ prefix when naming tables


## IN vs ANY
[How to use ANY instead of IN in a WHERE clause?](https://stackoverflow.com/questions/31191507/how-to-use-any-instead-of-in-in-a-where-clause/31192557#31192557)
There are two variants of IN expressions:

- expression IN (subquery)
- expression IN (value [, ...])

Similarly, two variants with the ANY construct:  

- expression operator ANY (subquery)
- expression operator ANY (array expression)

Internally, IN is rewritten with = ANY  
NOT IN is rewritten with <> ALL



## PostgreSQL Extensions

Use pgrx framework to build the extensions for postgres

### Full Text Search Extension


Two ways to poke with the way data storage engine in postgres
- Index access method   (when creating index with `CREATE INDEX` command as an option)
- Table Access method   (modify the way table data is stored, new introduced in 2019)



