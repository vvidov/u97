[📋 Table of Contents](../toc.md)

---

# U Update

Update existing record or row. 

## Modes

None.

## Conditions

The table for which the Update is requested is open. 

## Description

This request updates an existing record. All fields in the record are updated. 

For SQL-like DBMSs, the connector identifies exactly one record by either the primary key or the physical record address. For ISAM-like or record-level DBMSs, a Fetch mode 2 has prepared locking and positioning. The positioned record is the record to be updated. 

**Related Information**  

[Uniface I/O Behavior](UNIFACE_IO_behavior.md "Uniface allows you to access data in multiple DBMSs in a uniform way, simultaneously. The term DBMS is used generically here to describe any structured form of data storage that Uniface understands. According to this definition, a record management system such as RMS is also a DBMS. All the actions carried out on database tables or files occur via the DBMS interface.")