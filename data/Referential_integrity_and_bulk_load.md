[📋 Table of Contents](../toc.md)

---

# Referential Integrity During Bulk Load Procedures

Referential integrity may be violated during bulk load procedures such as importing and exporting data, so the RDBMS implementation of referential integrity must be disabled. However, to ensure that Cascade and Nullify foreign key rules are enforced when required, and the Uniface implementation must be enabled. The connector should support a connector option to control this behavior.

The Uniface bulk load procedure (used in /cpy, /imp, /ins, and so on) does the following

  1. Drops the referential integrity constraints and triggers in the database (using SQL generated in Open mode 5). 

  2. Enables the Uniface implementation of foreign key rules using a connector option. 

  3. Performs the bulk load. 

  4. Checks the database (using the SQL generated in Open mode 6). When problems are encountered, the records violating referential integrity have to be corrected. Repeat this step until no more errors occur. 

  5. Disables the Uniface implementation of foreign key rules (let theRDBMS enforce the rules). 

  6. Re-creates the referential integrity constraints and triggers in the database (using SQL generated in Open mode 4). 

## Connector Option

By default, Uniface handles referential integrity checking, using its own implementation of Cascade and Nullify delete constraints. For some databases, it is possible for the database itself to handle referential integrity checking. Depending which approach is use, it is recommended that the connector should support a connector option to either:

  * Disable the Uniface implementation (if it is enabled by default)

  * Enable the Uniface implementation (if it is disabled by default)

The option can be set in the assignment file using the setting USYS$XXX_PARAMS , where XXX is the connector mnemonic. The service function udgetasn can be used to read the setting from the assignment file. 

When the connector option is read, use the noconst flag in the uinfo structure during the info request to control or disable the CAS and NUL foreign key rules for deleting the one table. Perform a bitwise OR with the value 4 for the following options: 

  * 0enabled 

  * 3disabled 

**Related Information**  

udgetasn

uinfo

[Referential Integrity](Referential_integrity_1.md "Referential integrity is a standard feature of relational database design that prevents users or applications from entering inconsistent data. Most relational databases have referential integrity rules that you can apply when you create a relationship between tables.")