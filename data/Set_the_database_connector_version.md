[📋 Table of Contents](../toc.md)

---

# Configuring the Database Connector

When Uniface is installed, it is configured to use the default database for the platform. In most cases, you will need to configure Uniface to connect to a different database, or to several databases.

On Microsoft Windows, SQLite is the default database. 

On Unix and Linux, Sequential files are used as the default database. 

On OpenVMS, RMS is the default database.

On iSeries, DB2 is the only supported database

  1. Create or open the application assignment file.

For example, to change the database used for the Uniface Repository, edit dbms.asn. This file is included in the assignment files of several Uniface applications, including the Development Environment (idf.asn), Uniface Server (userver.asn), and Web Application Server (wasv.asn). 

  2. In the [DRIVER_SETTINGS] section, specify the connector and version, in the format Mnemonic {=} Version. 

If you omit this setting, or specify the incorrect version, the database connector cannot be used.

For example:
         
         [DRIVER_SETTINGS]
         ora = U7.1

where U7.1 specifies the connector version to be used for connecting to ORACLE.

  3. Optionally, specify parameters (known as connector options) for the connector, in the format USYS$Mnemonic_PARAMS Option {, Optionn} 

For example:
         
         [DRIVER_SETTINGS]
         ora = U7.1
         USYS$ORA_PARAMS = use_timestamp, open cursors 60

Database systems can vary a great deal in the functionality and features that they offer. By setting connector options, you can affect which features are enabled or disabled. Depending on the database, these can affect whether and how Unicode is supported, whether stored procedures are used, how locking is applied, and much more. Some connector options are common to several DBMS systems, others are unique. 

For more information, see the Uniface database connector documentation for your database. 

  4. In the [PATHS] section of the assignment file, define a logon path for the connector.

To access a local database, use the following format for the path assignment:

$PathName = Mnemonic: {Database} |{UserName} | {Password}

This path can now be referenced by other path definitions that need access to the same database. For example:
         
         [PATHS]
         $ORA        ORA:
         
         $SYS    $ORA
         $UUU    $ORA
         $DEF    $ORA
         $IDF    $ORA
         $WFM    $IDF

For more information, see [Path-to-Connector Assignments](Path_to_driver_assignments.md "Path-to-connector assignments are used in client assignment files to provide logon information for local database connectors, network connectors, and Uniface Servers.").

**Related Information**  

[Database Connectors](DBMSConnectors.md "To access, retrieve, and store data, Uniface provides database connectors that translate Uniface I/O requests into the target database's data definition and manipulation languages.")

[Database Connector Options](DatabaseConnectorOptions.md "Most Uniface database connectors have optional parameters, known as connector options. Connector options usually set database-specific parameters; some connector options are available on many database connectors.")

[Path-to-Connector Assignments](Path_to_driver_assignments.md "Path-to-connector assignments are used in client assignment files to provide logon information for local database connectors, network connectors, and Uniface Servers.")

[[DRIVER_SETTINGS]](_DRIVER_SETTINGS__1B9CD354671215F8CAC4363E06C05BBE.html "The \[DRIVER_SETTINGS\] section specifies the connector version and connector options for database parameters. The options available depend on the connector in use.")

[[PATHS]](_PATHS__B0236B10C625722C3F49EB784E470F60.html "Settings in the \[PATHS\] section direct paths to DBMS, network, or GUI connectors. Path assignments can include path-to-connector assignments and path-to-path assignments.")