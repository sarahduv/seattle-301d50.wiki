# SQL

While learning SQL, we often use just one database. However, the norm would be that our data is broken down and stored across multple orthogonal tables using a process called normalization.

### What is database normalization used for?
It is useful because it minimizes duplicate data in any single table. In addition, it allows for data to grow independently. For example: the database that is storing types of car engines can grow by itself, without having to also increase types of cars. Of course, this results in our queries being more complex.

### Multi-table queries with JOINs
You can access tables that share information by using a primary key that identifies that entity uniquely across the database. Using the JOIN clause in a query, you can combine row data across two separate tables using their unique key.

### INNER JOIN
This is a rpocess that matches rows from the first table and the second table, when they are both using the same key. Example below:

> `SELECT column, another_table_column, ...`
> `FROM mytable`
> `INNER JOIN another_table`
>     `ON mytable.id = another_table.id`
> `WHERE condition(s)`
> `ORDER BY column, … ASC/DESC`
> `LIMIT num_limit OFFSET num_offset;`

