### Create tables 

syntax :
```
CREATE TABLE <table> (<columns>)
```

example :
```
CREATE TABLE users (username, password)
```

### Insert into

insert data to a table :
```
INSERT INTO <table> VALUES (<values>)
```

example :
```
INSERT INTO users VALUES ("admin", "admin")
```

### Select

query data from table :
```
SELECT <columns> FROM <table> WHERE <conditions> and <conditions> ...
```

example :
```
SELECT username, password FROM users
SELECT password FROM users WHERE username = "admin"
```

the `*` token can be used to query everything.

### Delete

syntax :
```
DELETE FROM <table> WHERE <conditions>
```

### Update 

syntax :
```
UPDATE <table> SET <assignement> WHERE <conditions>
```

### Union

union two query together :
```
<select> UNION <select>
```

### The schema table

`sqlite` has a table called `sqlite_master`. Its `tbl_name` column stores the names of all the tables in the database (every database has something similar) :
```
SELECT tbl_name FROM sqlite_master
```

### Drop table

delete a full table :
```
DROP TABLE <table>
```
