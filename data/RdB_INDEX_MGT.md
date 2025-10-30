[📋 Table of Contents](../toc.md)

---

# Index Management on Rdb

Unique indexes and non-unique indexes are created as appropriate. 

Indexes are created at table creation time, which happens either on the fly or via the Create Table utility. 

The connector generates index names from table names. The index names consist of the table name followed by the letter i and the index number. For example, the index number 15 of the table employee is called employeei15.

The maximum length of an index name is 31 characters, including the i and the index number. If the index name exceeds 31 characters, the connector truncates the table name part so that the total length is exactly 31 characters.