
- timestamp: without timezone.(8 bytes)
- timestamptz: with timezone.(8 bytes)  DEFAULT (NOW() AT TIME ZONE 'UTC')

PostgreSQL stores the timestamptz in UTC value. 

- When you insert a value into a timestamptz column, PostgreSQL converts the timestamptz value into a UTC value and stores the UTC value in the table.
- When you query timestamptz from the database, PostgreSQL converts the UTC value back to the time value of the timezone set by the database server, the user, or the current database connection.