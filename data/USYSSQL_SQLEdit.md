[📋 Table of Contents](../toc.md)

---

# SQL Edit

Use the SQL Editor to send ad hoc queries to the database. This is only supported by databases that include a Data Manipulation Language (DML). 

You can connect to databases that support SQL, and to some others to a limited extent. For more information on the extent of support, see the DBMS connector documentation for your DBMS.

## Fields

  * Data PathDBMS or network path used to access the data. If you enter an incorrect path assignment on this form, an implicit and immediate apexit is generated; that is, you exit the application immediately.

  * SQL CommandSQL command to execute. Do not use a semicolon when entering the command. SQL statements that exceed 2 kilobytes are truncated. 

  * DBMS Outputquery results

## How to

  * Enter the data path and SQL command, then click SQL (or Ctrl+D) to run the query and display the query results.

The contents of the Data Path and SQL Command fields is retained for the duration of the Uniface session, so that you can return to the query without having to re-enter data. 

  * To display more data in the DBMS Output, resize the dialog box.

**Related Information**  

[Database Connectors](DBMSConnectors.md "To access, retrieve, and store data, Uniface provides database connectors that translate Uniface I/O requests into the target database's data definition and manipulation languages.")