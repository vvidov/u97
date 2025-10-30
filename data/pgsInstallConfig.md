[📋 Table of Contents](../toc.md)

---

#  Installation and Configuration  of PGS Connector

The PGS connector makes use of ODBC to connect to PostgreSQL database. You must therefore install the PostgreSQL ODBC driver before connecting Uniface to your PostgreSQL database.

## Installation

It is assumed that you have already installed a supported version of the PostgreSQL DBMS server.

  1. Obtain and install a supported version of the PostgreSQL client ODBC driver from < For supported versions, see the Uniface Platform Availability Matrix.

  2. Set up the DSN (Data Source Name) and database in ODBC. Choose Control Panel ► ODBC and follow the instructions on screen.

For example, define a System DSN, and select PostgreSQL Unicode.

![Note icon](../images/note_icon.gif)Note: It is strongly recommended that you use the Unicode PostgreSQL.

Figure 1. PostgreSQL ODBC Driver Configuration  
![Setting up the ODBC DSN](../images/pgsODBD_DSN.png)

![Note icon](../images/note_icon.gif)Note: The PGS connector ignores the user and password defined in the ODBC Driver Setup. 

  3. Click Datasource to edit Advanced options. 

Disable the LF<-> CR/LF conversion and set Level of rollback on errors to Statement. 

![Note icon](../images/note_icon.gif)Note: These settings prevent problems with overflow tables and segmented fields. 

Figure 2. Advanced Options  
![Advanced options for PostgreSQL ODBC Datasource](../images/pgsODBC_DSN_Options.png)

## Configuring Database Access

To configure Uniface to access a PostgreSQL database, edit the application assignment file. For example, you can edit the Uniface assignment file dbms.asn located in the \common\adm directory of the Uniface installation.

  1. In the [DRIVER_SETTINGS] section, declare the PGS connector and set any required connector options. For example:
         
         [DRIVER_SETTINGS]
         PGS     U1.0
         USYS$PGS_PARAMS identifiers = quoted

For more information, see [PGS Connector Options](pgsConnectorOptions.md "You can assign connector options by setting USYS$PGS_PARAMS in the \[DRIVER_SETTINGS\] section of the assignment file.").

  2. In the [PATHS] section, define a logical path to the PostgreSQL database you want to access. 

$DBMS_DEF PGS:Data Source:Schema|User|Password

     * $DBMS_DEFthe default logical path Uniface uses for the application database. 

     * DataSourceconnection string for the ODBC Data Source Name (DSN). For example: PostgreSQL35W

     * Schemaname of a schema in the Database. For example: public.

     * UserName and Passworduser and password for the database. 

For example:
    
    [PATHS]
    $DBMS_DEF PGS:PostgreSQL35W:public|signor|password

For more information, see Configuring the Database Connector, [Database Access](dbmsAccess.md "Uniface automatically opens the DBMS when a read or write Proc statement is issued. The path and logon details for the specific database \(or databases\) can be provided in an assignment file, a command line instruction, or in open Proc instruction."), and [Path-to-Connector Assignments](Path_to_driver_assignments.md "Path-to-connector assignments are used in client assignment files to provide logon information for local database connectors, network connectors, and Uniface Servers.").

## Using PostgreSQL as the Uniface Repository

PostgreSQL can be used for the Uniface Repository. To do so:

  1. Use the SQL scripts provided with the installation kit to create the Repository. Edit the scripts before running them to add a set schema statement (set schema 'public';). These scripts create the necessary tables, indexes, triggers, and stored procedures. 

  2. In the dbms.asn file located in the \common\adm directory, define a path to point to the PGS logon path. For example:
         
         [PATHS]
         $PGS PGS:

**Related Information**  

Uniface Repository