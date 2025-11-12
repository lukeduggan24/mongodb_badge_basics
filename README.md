# MongoDB Overview

![Overview](images/MongoDB_overview.png)

# MongoDB Relational to Document Model

![Relational to Document Model](images/MongoDB_relational_to_document_model.png)




Two key difference that stood out to me bewteen the two were the data structure and schema flexibility. 
The relational databases uses a fixed schema having tables, rows, and columns. 
While the MonogoDB uses a flexible document oriented schema, the documet is able to have different fields, arrays, or nested objects. 
MongoDB is great for rapidly changing data while relational DBs enforce structure and consistency. 
Another difference is the handling relationships. 
For relational DBs the relationships are managed with foreign keys and joins, then for complex queries that involve multiple tables you would perform joins at query time. 
When it comes to MongoDB the relationships are handled from embedding or referencing, what embedding does is avoids joins and improve the read performance for any common access patterns. 
MongoDB is able to optimize read-heavy queries by keeping related data together while relational DBs is optimized for normalized data and complex multi-table queries.
An obvious healthcare scenario for using a non-sql database like MongoDB is electronic health records (ehrs) why MongoDB would be appropriate for this is from its flexible schema for heterogeneous data, also embedded documents for related data, it has scalability for large and complex datasets, and it has rapid iteration and evolving requirements.