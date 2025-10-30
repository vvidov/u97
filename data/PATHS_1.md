[📋 Table of Contents](../toc.md)

---

# [PATHS]

Settings in the [PATHS] section direct paths to DBMS, network, or GUI connectors. Path assignments can include path-to-connector assignments and path-to-path assignments.

$Path {=} Connector1 {+ Connector2 ... + Connectorn}

The syntax for a path-to-path assignment is:

$Path {=} $DestinationPath

## Arguments

  * $Pathname of a default path (for example $SLE), an installation path (for example $INS_SLE), or a user-defined path (for example $MYPATH).

  * $DestinationPathname of a default path (for example $SLE), an installation path (for example $INS_SLEL), or a user-defined path (for example $MYPATH).

  * Connectorone or more connector paths, separated by plus signs (+).

![Note icon](../images/note_icon.gif)Note: To encrypt a connector path that includes a user name and password, you can use the Pathscrambler utility. For more information, see [pathscrambler.exe](pathscrambler_exe.md "The pathscrambler.exe executable takes an assignment file, text string, or path definition as input, and returns an assignment file or string in which specific data is encrypted and/or encoded. The returned file or string is used to obfuscate sensitive information in Uniface assignment files, Java Servlet settings, an the Proc open command.") and [Encrypting Path Definitions](Scramble_username_and_password_in_path_definitions_using_pathscrambler_exe.md "Use pathhcrambler.exe to encrypt logon strings and other sensitive information in assignment files, servlet settings, the /log \(login\) command line switch, and the open Proc command.").

## Description

For more information on configuring logon paths for specific connectors, see the following table: 

Table 1. Connector Logon Path Information Connector |  Logon Path Information  
---|---  
DB2 |  [Database Access on DB2](DB2U_LOGON_PATH.md)  
DBE |  [Database Access on DBE](DBE_DatabaseAccess.md "A DB2 Everyplace database is actually a directory in which files reside which represent database objects such as tables.")  
EDB |  [Database Access on EDB](EDB_DatabaseAccess.md)  
Informix |  [Database Access on Informix](INF_LOGON_PATH.md)  
Open Ingres |  [Database Access on Ingres](INS_DatabaseAccess.md)  
LDAP |  [Database Access on LDAP](LDAPLogonPath.md)  
MS-SQL |  [Database Access on Microsoft SQL Server](MSS_LOGON_PATH.md)  
MySQL |  [Database Access on MySQL](MySQL_LOGON_PATH.md)  
ODBC |  [Database Access on ODBC](ODBC_LOGON_PATH.md)  
ORACLE |  [Database Access on Oracle](ORACLE_LOGON_PATH.md)  
Rdb |  [Database Access on Rdb](RdB_LOGON_PATH.md)  
RMS |  Logon information is not required  
Sequential |  [Database Access on SEQ](Sequential_files_driver_LOGON_PATH.md)  
SOLID |  [Database Access on solidDB](SOLID_LOGON_PATH.md)  
SQLite |  [Database Access on SQLite](SLE_DatabaseAccess.md "The SLE connector uses the embedded SQLite library to access and manipulate the DBMS file.")  
Sybase |  [Database Access on Sybase](SYB_LOGON_PATH.md)  
Text |  Paths should only be specified for files. Logon information is not required.   
  
The following example assignment file specifies that the path for the development repository ($idf) is redirected to a local MySQL database, the default path ($def) is redirected to a remote Oracle database, and that the system preferences path ($sys) and the run-time repository path ($uuu) are redirected to a local Sequential database:

     [PATHS]
    $idf = MQL:host:database|username|password
    $def = tcp:servermachine+13001|user|password|ust + ora:oracle|user|password
    $seq = seq:|||
    $sys = $seq
    $uuu = $seq

The following assignment specifies paths to a remote Uniface server with UST myasv:

     [PATHS]
    $asv = tcp:servermachine+13001|user|password|myasv + sru:||

**Related Information**  

[Path-to-Connector Assignments](Path_to_driver_assignments.md "Path-to-connector assignments are used in client assignment files to provide logon information for local database connectors, network connectors, and Uniface Servers.")

[Path-to-Path Assignments](Path_to_path_assignments.md "Path-to-path assignments are used to direct one path to another path. This enables several paths to be directed to one path which opens a single channel to a DBMS.")