[📋 Table of Contents](../toc.md)

---

# Load Definitions Utility for DB2

The Load Definitions utility is supported for DB2. It loads database table definitions from the data dictionary of the selected DBMS into the Uniface model. 

Before using the Load Definitions utility:

  1. For all DB2 platforms, define a $DB2 path in the [PATHS ] section of the assignment file. For more information, see Database Access on DB2.

  2. Ensure that stored procedures are disabled. 

  3. Edit the [ENTITIES] section of your assignment file to direct the entity definitions. For example

     * To allow the Load Definitions utility to read the DB2 database dictionary tables of a DB2/Workstation database, which are owned by the special DB2 user, enter the following assignment in the ..asn file: 
           
           [ENTITIES]
           *.DB2WS_SYSIBM $DB2:SYSIBM.*.* 

These assignments allow the Load Definitions utility to read the DB2 database dictionary tables, which are owned by the special DB2 user, SYSIBM. 

The settings may be made in either the client or server assignment file, although it is better practice to add such settings to the assignment file of the system on which the DB2 connector is running. 

**Related Information**  

Load Definitions Utility

Importing Data Definitions From a DBMS