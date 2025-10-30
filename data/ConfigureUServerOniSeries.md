[📋 Table of Contents](../toc.md)

---

# Configuring Uniface on iSeries

To configure Uniface, you need to edit assignment files of the Uniface Router, Uniface Servers, and client applications so that they can locate and access databases and files on iSeries. 

During installation, the installer creates the following assignment file members: 

  * DBMSassignment file member that specifies the DBMS connector and location.

  * UROUTERassignment file member for the Uniface Router, containing server name (UST) declarations that specify Uniface Servers with different parameters. 

  * USYSglobal client assignment file member, containing settings that are used by all client applications for objects that are not assigned locally.

  * WASVclient assignment file member for the Uniface Web Application Server 

  * UDEPLOYclient assignment file member for the Uniface Deployment Utility

  1. Ensure that a collection exists into which data can be stored or from which data can be retrieved. 

A collection is a library that contains DB2 catalog tables, a journal named QSQJRN, and one or more journal receivers named QSQJRNxxxx, where xxxx is a number starting at 0001. SQL will create tables in a collection that will hold your business data. 

The collection to be used can be an existing collection in which data resides. Otherwise, create a new collection. To do so, use the create collection LibraryName SQL statement.

  2. Obtain the name of the local relational database directory entry to be used by Uniface.

To find out this name is, enter the command WRKRDBDIRE to show all relational databases known to the system. The one that has *LOCAL as its Remote Location is the one you need.

For example, if there is a line that looks like the following:
         
         _ MY_AS400 *LOCAL Local Default Database

then MY_AS400 is the name you need.

  3. If there is no local database entry, create one. 

Use WRKRDBDIRE, enter a `1` on the top line in the Option column and a name for your local relational database. Then press Enter. 

  4. Modify the member DBMS to specify the correct DBMS connector and location. 

The member DBMS contains the following settings (assuming the DB2 U3.0 connector): 
         
         [DRIVER_SETTINGS]
         DB2 U3.0
         USYS$DB2_PARAMS segmented fields : off
         
         [PATHS]
         ; In the DB2 path below, replace RDBDIRE by the
         ; name of the local relational database.
         ; Use WRKRDBDIRE to obtain this name.
         ; Also replace LIBRARY with the name of the
         ; collection that the userver should use by default.
         ; Specify a username and password if you need the
         ; DB2 U3.0 connector to run in Server mode, otherwise
         ; it runs in Normal mode.
         ; See the DB2 Connector documentation
         ; for more information about Server mode.
         $DB2 = DB2:RDBDIRE:LIBRARY||
         $SYS $DB2
         $UUU $SYS
         $IDF $SYS
         $DEF $SYS

In the $DB2 assignment, replace the RDBDIRE and LIBRARY with the correct relational database directory entry and collection name.

![Note icon](../images/note_icon.gif)Note: Be careful not to delete the first colon after DB2, the colon after the end of the database directory name, or the vertical bars.

For more information, see [Configuring DB2 Database Access on iSeries](Access_the_iSeriesDB2database_using_DB2U3x.md "You can access DB2 databases using the DB2 DBMS connector.").

  5. Modify the UROUTER assignment file member to specify USTs that can be used to start the Uniface Server with different parameters.

  6. Modify the client assignment file member to define the Uniface Server connector path. In the [PATHS] section, specify a path to the Uniface Server, using the following syntax:

$DB2 TCP: iSeriesMachineName+PortNumber |User|Password {|UST} {/ex}

     * iSeriesMachineNamenetwork node name for the host, for example iSeries or 127.0.0.1 The format of iSeriesMachineName determines the TCP protocol version to be used. 

     * PortNumberport number on which the Uniface Router listens; default is 13001. For more information, see Ensure TCP/IP Connectivity.

     * User and Passwordstarting with V5R1, user names and passwords can be case-sensitive.

     * USTUniface Server Type; specifies the name of a specific Uniface Server that is declared in the [SERVERS] section of the Uniface Router assignment file, for example DATA or ASV. If UST is omitted, the default server type is used, which is DEFAULT.

     * /exUniface Server running on iSeriesMachineName is exclusive for this client session. The Uniface Server will not be shared with other client sessions. For more information, see /ex.

## Example: Uniface Server Connector Paths

For example: 

  * The following assignment causes the Uniface Router to start a shared Uniface Server of type ANY on your iSeries:
        
        $DB2 TCP:iSeries+13001|user|pass

This server can act as a database server, application server, or file server. Because it is shared, multiple clients (of the same user, and with the same UST) can sometimes share the same Uniface Server.

  * The following assignment causes the Uniface Router to start a shared Uniface Server of type DB2 (a database server) on your iSeries:
        
        $DB2 TCP:iSeries+13001|user|pass + DB2:RDBDIRE:LIBRARY||

The RDBDIRE and LIBRARY in this line are the same as in the DBMSs assignment file on the serverthey must be replaced by actual values.

  * The following assignment causes the Uniface Router to start a shared Uniface Server using the parameters specified by the wasv UST, defined in the Uniface Router assignment file:
        
        $DB2 TCP:iSeries+13001|username|password|wasv

  * The following assignment causes the Uniface Router to start an _exclusive_ Uniface Server of type DB2:
        
        $DB2 = TCP:iSeries+13001|user|pass -ex

![Note icon](../images/note_icon.gif)Note: We recommend that you _always_ use an exclusive database server or ANY server, rather than a shared Uniface Server when using sql Proc (or the SQL workbench) to make changes to the database. 

When two or more clients use the same DB2 server or the same ANY server to do sql Proc (or use the SQL workbench), their database transactions will be mixed up. This happens when they log on to the Uniface Router with the same user name, password, and UST, and it is a shared Uniface Server. 

This means that one of these clients can read uncommitted changes made by the other, and commits and rollbacks will apply to both clients, because they are in a single transaction. 

**Subtopics**

  * [Configuring DB2 Database Access on iSeries](Access_the_iSeriesDB2database_using_DB2U3x.md)  
You can access DB2 databases using the DB2 DBMS connector.
  * File Access on the iSeries  
File access on the iSeries occurs via a Uniface Server (USERVER) of type ANY or FIL. 

**Related Information**  

[Configuring Applications](configuration_IS.md "Deploying an enterprise application is largely a matter of configuring the environment to ensure that all components are running in the appropriate locations and that Uniface is able to find them. Configuration files ensure that the Uniface runtime environment can locate and initialize the application components correctly.")

Configuring the Uniface Server

Path-to-Connector Assignments

Paths and Path Assignments