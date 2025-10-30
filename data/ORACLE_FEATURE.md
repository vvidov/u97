[📋 Table of Contents](../toc.md)

---

# Oracle Connector Features

The Oracle DBMS connector includes the following features:

  * Large object supportthe U6.x connector offers Oracle8 large object (LOB) support. For details, see the next section.

  * Lightweight SessionsUniface applications can log on to Oracle using lightweight sessions. These can be specified in the path assignment in the assignment file. A new connector option is available for lightweight sessions tuning. 

  * Stored Packagesthe connector creates stored packages to improve performance when accessing the database. 

  * Statement caching and cursor management

  * Oracle Wildcard Characters in Retrieve Profilesthe connector uses the ESCAPE SQL clause with the LIKE operator to force the correct interpretation of Oracle wildcard characters when they are used as literal characters in Uniface retrieve profiles. 

  * Mapping of candidate keysUniface candidate keys are mapped to the Unique Key constraint instead of to unique indexes. 

  * Number of concurrent logon pathsthe maximum number of concurrent logon paths to Oracle has been increased from four to a theoretical maximum of 32,767. 

  * Use of Oracle array fetchingOracle array fetching is used wherever possible. Using it improves the client/server communication performance. This is particularly important when using SQL*Net. You can configure the array size using the connector options. 

  * Step size configurationyou can use a connector option to configure the step size of the Uniface stepped hitlist mechanism. 

  * Support for Oracle automatic logonsUniface applications can log on to Oracle using the operating system user identification, instead of supplying a user name and 3GL services password in the Uniface logon path information. 

  * 3GL servicesuser-defined 3GL can access Oracle using the Pro*C/C++ precompiler interface on the same logon path as the ORA connector. You can use both the Pro*C/C++ precompiler and the OCI interface in one application to access Oracle. You can use the OCI interface to access Oracle on the same path as the ORA connector, but not the Pro*C/C++ precompiler. 

  * Unicode supportthe sql Proc statement and SQL Workbench can handle Unicode data from Oracle. 

![Note icon](../images/note_icon.gif)Note: To be able to work with Unicode in SQL Workbench, Oracle Service Stored procedures, and where clauses, $def_charset must be set to UTF8. 

Unicode is also supported in user names and passwords, service stored procedures, and in Oracle error messages.

The following additional features and enhancements are available: 

  * The connector generates the optimizer hint FIRST_ROWS whenever appropriate. 

  * You can now change the value of the NLS_DECIMAL_CHARACTERS parameter within Oracle. 

  * A value can be returned from PL/SQL statements in the sql Proc statement and the SQL Workbench, but only if it is possible to convert it to the Varchar2 storage format. 

  * Uniface encloses identifiers in SQL and PL/SQL statements in double quotation marks ("). As long as packages are disabled when you connect to the database, you may use Oracle reserved words for entity and field names in the application model, which improves the portability of Uniface applications across DBMSs. It is recommended, however, that you avoid using Oracle reserved words wherever possible. 

## Large Object Support

Uniface segmented fields are mapped to Oracle CLOB and BLOB data types. This means that both Uniface and non-Uniface tools can access very large Oracle fields containing text or binary data. Other large fields are implemented using overflow tables containing Long and Long Raw fields. 

## Statement Caching and Cursor Management

Resources (usually processing time) used for purposes that are incidental but necessary is referred to as overhead. Uniface optimizes overhead use in the following ways: 

  * The Oracle connector maintains a cache of the most recently used SQL and PL/SQL statements. This reduces both the number of parse calls and improves the client/server performance. 

  * The connector uses the Oracle combined execute/fetch feature. 

  * Unnecessary rebinding of placeholders is avoided wherever possible. 

  * When stored packages are used, client/server communication is reduced considerably. A stored package requires the client/server overhead of only one statement, but it contains many I/O requests. 

  * The query generated for the selectdb Proc statement is cached. 

  * Deferred parsing is used. 

You can see significant performance improvements when: 

  * SQL*Net is used. 

  * Your application accesses many different tables with a variety of I/O requests.