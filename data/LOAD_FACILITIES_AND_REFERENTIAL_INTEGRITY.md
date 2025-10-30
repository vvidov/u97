[📋 Table of Contents](../toc.md)

---

# Load Facilities and Referential Integrity

Referential integrity can be temporarily violated while loading large amounts of data in related entities. Uniface provides utilities that allow large-scale loading of data into Uniface; 

Uniface provides the following functionality for loading data into databases:

  * Import Repository Objects dialog

  * Convert Data utility

  * Various installation options using the[/ins](ins.md "Install \(or reinstall\) the requested Uniface information from the installation kit.") command line switch

  * The [/cpy](cpy.md "Copy data from one DBMS to another.") command line switch (when the target for the data conversions is not TRX or XML)

Referential integrity can be temporarily violated if one or more occurrences of a many entity in a relationship is loaded before the related occurrence of the one entity has been loaded. The violation ceases as soon as the related occurrence of the one entity is also loaded.

Uniface regularly commits at short intervals during large load operations (unless disabled with a connector option), because many DBMSs impose restrictions on the size of transactions. This can result in related occurrences being stored in separate transactions, which temporarily violates referential integrity. If a commit occurs in a DBMS, that is, referential integrity has been violated, the DBMS will rollback the transaction.

For this reason, you need to temporarily disable the DBMS enforced referential integrity when performing a batch load operation.

**Related Information**  

[Data Export, Import, and Conversion](EXPORTING_AND_IMPORTING.md "Exporting, importing, and data conversion are all processes that copy data from one format to anotherfrom DBMS to file, file to DBMS, DBMS to DBMS, or file to file. Uniface provides export, import, and data conversion functionality that is available from the Uniface Development Environment, the command line, and Proc commands.")

[Convert Data Utility](Convert_Data_utility.md "The Convert Data Utility enables you to convert data between all supported DBMS formats as well as converting to and from Uniface export files.")