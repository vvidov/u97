[📋 Table of Contents](../toc.md)

---

# * Wildcard delete/nullify

Nullify or delete using a wildcard. 

## Modes

Mode 0. This mode deletes all records identified by the profile.

Mode 1. This mode updates the foreign key fields to NULL (the DBMSs native missing value symbol) for all records identified by the value of the relevant foreign key fields. 

## Conditions

The table for which the wildcard is requested is open. 

## Description

This request performs cascading and NULL deletes using wildcard characters in a profile. 

**Related Information**  

[Uniface I/O Behavior](UNIFACE_IO_behavior.md "Uniface allows you to access data in multiple DBMSs in a uniform way, simultaneously. The term DBMS is used generically here to describe any structured form of data storage that Uniface understands. According to this definition, a record management system such as RMS is also a DBMS. All the actions carried out on database tables or files occur via the DBMS interface.")