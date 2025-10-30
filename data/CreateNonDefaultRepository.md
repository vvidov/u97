[📋 Table of Contents](../toc.md)

---

# Configuring a Different Database as the Repository

Uniface uses SQLite as its default Repository. To use another database, you need to configure the Uniface Development Environment after it is installed.

## Before You Begin

You must have administrator privileges to create the database and the tables.

Ensure that the database you want to use is supported as a Uniface Repository. See the Platform Availability Matrix.

  1. Create a new database. For database servers, create a new database in your target database environment. For more information, consult your database product documentation, or contact your database administrator for assistance.

  2. Create the database tables in the target database environment using the appropriate SQL script file for your database.

The Uniface repository scripts are located in \uniface\sql subdirectory of the Uniface installation. 

  3. Edit the dbms.asn assignment file in UnifaceDis\common\adm to set the correct database connector and parameters.

Alternatively, you can edit another assignment file to override the default specified in UnifaceDis\common\adm\dbms.asn. For example, UnifaceDis\uniface\adm\ide.asn. 

Follow the instructions and settings in these files to direct the Uniface applications to use your newly created database. For more information, see the Uniface database connector documentation for your database.

For more information, see Configuring the Database Connector.

**Related Information**  

Database Connectors

[Development Repository](apsRepositories.md "Uniface development objects are stored in the Repository. During installation, SQLite is installed as the default Repository, but you can use any supported SQL-capable DBMS.")