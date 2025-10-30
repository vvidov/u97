[📋 Table of Contents](../toc.md)

---

#  Index Management on Informix

Nonunique indexes are created at table creation time, on the fly, or via the Create Table utility. For allowed storage formats, see [Informix Data Packing](INF_DATA_TYPES.md). 

Informix OL uses a partition to store index information. Depending on the system, this partition page is 2 KB or 4 KB in size. The upper limit for the number of indexes per table is 100.

## Index names

Index names consist of the table name, followed by an index number: TableName N. Index names can be up to 18 characters longindex names longer than this are truncated. For example, a table named test with an index number of 2, has the index name test2.