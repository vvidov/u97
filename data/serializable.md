[📋 Table of Contents](../toc.md)

---

# serializable

Isolation level serializable (default). 

USYS$RDB_PARAMS = serializable

USYS$RDB_PARAMS = Z

## Use

The serializable(Z), (read committed (R), and repeatable read (P) connector options are mutually exclusive. 

## Description

The isolation level of a transaction can be set using Rdb 7.0. There are three possibilities: 

  * serializablehighest level of transaction isolation. Long term locks are placed on various database resources while a transaction is executing. Serializable transactions ensure data consistency at the expense of concurrency. Serializable occurs by default. 

  * read committeddata items read by a read committed transaction can be updated by another transaction before the read committed transaction finishes. 

  * repeatable readdata items read by a repeatable read transaction cannot be updated by another transaction before the repeatable read transaction finishes. 

![Note icon](../images/note_icon.gif)Note:  Read-only transactions are always serializablethey use a snapshot of the database and are immune to interference from other transactions. 

For more information about isolation levels, see your Rdb documentation and the general RDBMS literature. 

**Related Information**  

[read committed](read_committed.md "Isolation level real committed.")

[repeatable read](repeatable_read.md "Isolation level repeatable read.")