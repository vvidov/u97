[📋 Table of Contents](../toc.md)

---

# Configuring DB2 Database Access on iSeries 

You can access DB2 databases using the DB2 DBMS connector.

The DB2 connector for iSeries can operate in two distinct modes:

  * Normal modeuses the same implicit connection to the database that every iSeries job has to access database objects. Therefore, no user name or password is needed in the DB2:RDBDIRE:LIBRARY|| path. This behavior is similar to the operation of the DB2 U2.1 connector, which is no longer supported.

Since there is only one such implicit connection, this mode is unsuitable for parallel transactions. The component property TRANSACTION=TRUE will not work. 

  * Server modesupports parallel transaction functionality, which requires multiple, simultaneous connections to the database, each having its own commitment control. Each connection must be explicitly established by logging on to the database. To use Server mode, you must specify a valid user profile name and password in the DB2: path, for example,
        
        $DB2 = DB2:RDBDIRE:LIBRARY|User|Pass 

Server mode uses iSeries technology by that name.

The presence or absence of the user name determines whether the connector uses Server mode or Normal mode. 

For more information about Server mode on the iSeries, refer to the iSeries database documentation about Server mode on the IBM Web site. 

  1. Edit the DBMS assignment file member to specify the connector and path: 
         
         [DRIVER_SETTINGS]
         DB2 U3.0
         
         [PATHS]
         $DB2 = DB2:RDBDIRE:Library||

  2. Set the connector settings as required.

![Note icon](../images/note_icon.gif)Note: If you need to access tables with the DB2 U3.x connector that were created by the DB2 U2.1 connector, and the corresponding entities contain segmented fields (for example, fields with packing code SC*), set the segmented fields connector setting off:
         
         [DRIVER_SETTINGS]
         DB2 U3.0
         USYS$DB2_PARAMS  segmented fields : off 

  3. Edit the client (or IDF) assignment file to direct the $DB2 path to the machine running the Uniface Router.

For example, use the same $DB2 settings as in the servers assignment file (see the contents of the member DBMS) to start a Uniface Server of type ANY:
         
         $DB2 = TCP:iSeries+13001|user|pass
         $DEF = $DB2

This is enough to allow the client to access tables in the iSeries library specified in the $DB2 path of the servers assignment file. 

To start a Uniface Server in the role of a database server:
         
         $DB2 = TCP:iSeries+13001|user|pass + DB2:RDBDIRE:LIBRARY||
         $DEF = $DB2

(The RDBDIRE and LIBRARY words in this line are the same as in the DBMSs assignment file on the serverthey must be replaced by actual values.)

![Note icon](../images/note_icon.gif)Note: Be careful not to delete the colons or the vertical bars in the $DB2 setting.

![Note icon](../images/note_icon.gif)Note: Tables that do not exist are created on the fly, but the library itself (which must be a collection) is notit must already exist.

  4. If you want to use DB2 as the Uniface Repository, run the SQL scripts using the command: 
         
         RUNSQLSTM DFTRDBCOL(Library)

The following SQL scripts are provided by Uniface in the distribution kit to create the Uniface Repository:

Table 1. DB2 Create Table SQL Scripts for iSeries (AS/400) Application Model |  DB2 U3.x SQL script  
---|---  
DICT |  db23as4dt.sql  
PRINTER |  db23as4pt.sql  
STATE |  db23as4at.sql  
SYSENV |  db23as4st.sql  
TEXT |  db23as4tt.sql  

**Subtopics**

  * Load Definitions for DDS-Generated Physical Files  

**Related Information**  

segmented fields