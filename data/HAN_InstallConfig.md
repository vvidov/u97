[📋 Table of Contents](../toc.md)

---

#  Installation and Configuration  of HAN Connector

SAP HANA provides ODBC client interfaces for connecting applications as part of the SAP HANA client software package. The Uniface HAN connector uses this interface to address SAP HANA databases.

## Installation

The SAP HANA client can be installed on Microsoft Windows and Unix/Linux operating systems, as well as on a SAP HANA server host during server installation. When you install SAP HANA on a client machine: 

  * On Windows, a DLL is installed on the client machine, either hdbodbc.dll for 64-bit systems or hdbodbc32.dll for 32-bit systems.

  * On Linux and Unix, a shared object called libodbcHDB32.so for 32-bit and libodbcHDB.so for 64-bit systems.

## Configuring Database Access

To configure Uniface to access a SAP HANA database, edit the application assignment file. For example, you can edit the Uniface assignment file dbms.asn located in the \common\adm directory of the Uniface installation.

  1. In the [DRIVER_SETTINGS] section, declare the HAN connector and set any required connector options. For example:
         
         [DRIVER_SETTINGS]
         HAN     U1.0 ; mandatory declaration
         USYS$HAN_PARAMS = procs:off, hs:on, identifier case:upper  ; optional parameters

For more information, see [HAN Connector Options](HAN_ConnectorOptions.md "You can assign connector options by setting USYS$HAN_PARAMS in the \[DRIVER_SETTINGS\] section of the assignment file.").

  2. In the [PATHS] section, define a logical path to the SAP HANA database you want to access. 

$HAN HAN:ServerName+Port:Schema|User|Password

     * $HANlogical path to the SAP HANA database. 

     * ServerNamename of the the host server

     * Portport number

     * Schemaname of the schema where the data is to be found

     * UserName and Passworduser and password for the database. 

For example:
    
    [PATHS]
    $HAN HAN:Asterix+30015:MyDatabase||

For more information, see Configuring the Database Connector, [Database Access](dbmsAccess.md "Uniface automatically opens the DBMS when a read or write Proc statement is issued. The path and logon details for the specific database \(or databases\) can be provided in an assignment file, a command line instruction, or in open Proc instruction."), and Path-to-Connector Assignments.

## Using SAP HANA as the Uniface Repository

SAP HANA cannot be used for the Uniface Repository. SQL scripts for creating repository tables are not provided.