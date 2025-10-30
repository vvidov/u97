[📋 Table of Contents](../toc.md)

---

# Create Table Utility for DB2

The Create Table utility creates a script which contains syntactically correct SQL for creating tables and indexes. It generates create table and create index statements complete with definitions for primary keys. 

You may want to edit these scripts to change the user name or database name, add comments, add foreign keys, or make other changes that reflect requirements specific to your application.

In particular, you may want to use the SQL scripts provided with the connector to create the Uniface system information tables in a controlled manner, instead of on-the-fly. 

Tables may be created on the fly in the development and test environments, but in a production environment, it is recommended that they be created in a more controlled manner. When an application is ready to go into production, you may want to make sure that the tables are created correctly with all the relevant definitions. 

If there is no database connection, the utility assumes that the database is non-unicode (for compatibility) and will therefore add the CCSID clause if there is a W field or $DEF_CHARSET is UTF8. 

If there is a database connection, the database to which Uniface Development Environment is connected determines whether the CCSID clause is necessary, and whether a W field is mapped to [VAR]CHAR or [VAR]GRAPHIC. 

**Related Information**  

[Create Table Utility](Create_Table_utility.md "The Create Table utility generates SQL command scripts needed to build the database tables required for the application data.")