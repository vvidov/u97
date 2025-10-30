[📋 Table of Contents](../toc.md)

---

# Create Script Utility for Sybase

The Create Script utility is required when Sybase, rather than Uniface, is handling referential integrity.

If the dbms ri option is enabled, run the Create Script utility to generate the Transact-SQL scripts required to: 

  * Create DBMS referential integrity controls. 

  * Drop DBMS referential integrity controls. 

  * Verify referential integrity by checking for unlinked foreign keys which are not NULL. 

The output of the Create Script utility must be modified to access the appropriate database. The following must be added to the beginning of each script: 

use DatabaseName

go

where DatabaseName is the database in which the entities should be created. 

**Related Information**  

Create Script Utility

[dbms ri](dbms_ri.md "Enable Sybase referential integrity controls.")