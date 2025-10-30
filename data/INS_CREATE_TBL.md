[📋 Table of Contents](../toc.md)

---

# Create Table Utility for Ingres 

The Create Table utility is fully supported. 

If you have set the P connector option, the Create Table utility generates stored procedures for each table. 

## Permissions on Tables

The Create Table utility generates tables with _public_ permissions, whereas tables generated on the fly have restricted access. Only the person who generated the tables has access. 

**Related Information**  

[Create Table Utility](Create_Table_utility.md "The Create Table utility generates SQL command scripts needed to build the database tables required for the application data.")