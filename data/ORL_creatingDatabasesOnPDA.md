[📋 Table of Contents](../toc.md)

---

# Creating Oracle Lite Databases on a PDA

Before using a Uniface application on Windows CE, you must create the Oracle Lite database files.

Oracle Lite databases are files with extension .odb. The objects in these databases are not accessible outside of Oracle. 

To create an Oracle Lite database on a PDA, you can:

  * Use MSync to get a publication with a copy of a database maintained by the Mobile Server, with full synchronisation capabilities

  * Use MSql to create a local database. 

To use MSql to create a local database:

  1. Start Msql on the PDA, and go to the Tools tab.

  2. Enter a database name and click Create.

An .odb file is created with the database name in the root of your storage card (if you inserted one), or in \Orace if not. The location of the database is recroded in \Orace\odbc.txt.

  3. If you move the database file to another location, edit \Orace\odbc.txt accordingly.

  4. To access the database, use the username `SYSTEM`; no password is required.

The following catlog tables are created in an ORL database:

  * ALL_COL_COMMENTS 

  * ALL_CONSTRAINTS 

  * ALL_CONS_COLUMNS 

  * ALL_INDEXES 

  * ALL_IND_COLUMNS 

  * ALL_OBJECTS 

  * ALL_SEQUENCES 

  * ALL_SYNONYMS 

  * ALL_TABLES 

  * ALL_TAB_COLUMNS 

  * ALL_TAB_COMMENTS 

  * ALL_USERS 

  * ALL_VIEWS

  * CAT 

  * COLUMN_PRIVILEGES 

  * TABLE_PRIVILEGES 

  * USER_OBJECTS 

Other tables are:

  * DUAL (dummy table) 

  * SNAPSHOTS (only exists during replication)