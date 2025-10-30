[📋 Table of Contents](../toc.md)

---

# Create Script Utility For Microsoft SQL Server

You can use the Create Script utility to generate the Transact-SQL scripts required to perform the following: 

  * Create the DBMS referential integrity records 

  * Drop the DBMS referential integrity controls 

  * Verify the referential integrity by checking for unlinked foreign keys that are not NULL 

You must modify the output of the Create Script utility to access the appropriate database. Enter the following at the beginning of each script: 

    use DatabaseName
    go
    set QuotedIdentifier on|off
    go