[📋 Table of Contents](../toc.md)

---

# info

Returns information about the specified EDB database.

sql "info DatabaseName"

## Return Values

This statements returns the following information about the specified database: 

  1. Number of sort orders 

  2. Database type number (user-defined number) 

  3. Number of records in the database 

  4. Whether it has a primary key and how many fields are part of this primary key sort order 

  5. List of all the fields with their types and names. Fields that are part of the primary key sort order have a prefix (x), where x is the position in the primary key sort order. 

The number of properties in the database (or fields in the table) is returned in $status.