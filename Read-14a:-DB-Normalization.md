What is Database Normalization?

- Database normalization is a process used to organize a database into tables and columns.  The idea is that a table should be about a specific topic and that and only supporting topics included.

Why is this important?

- By limiting a table to one purpose you reduce the number of duplicate data contained within your database. This eliminates some issues stemming from database modifications.

Reasons for Database Normalization:

- There are three main reasons to normalize a database.  The first is to minimize duplicate data, the second is to minimize or avoid data modification issues, and the third is to simplify queries. 

What are the three modification anomalies that can occur?

- Insert Anomaly
- Update Anomaly
- Deletion Anomaly

What are the three common forms of database normalization and what are their abbreviations?
- 1st, 2nd, and 3rd normal form. 
- 1NF, 2NF, and 3NF respectively. 

First Normal Form: The information is stored in a relational table with each column containing atomic values. There are no repeating groups of columns.

Second Normal Form: The table is in first normal form and all the columns depend on the table’s primary key.

Third Normal Form: The table is in second normal form and all of its columns are not transitively dependent on the primary key






