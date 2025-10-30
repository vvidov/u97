[📋 Table of Contents](../toc.md)

---

# Database Access on Oracle 

## Open/Close Support

The open and close Proc instructions are fully supported. 

## Logon Path

You can specify the logon path to Oracle in the following ways: 

  * In the Proc language open statement: 

open "{Database}|{UserName}|{Password}", "PathName"

(The open and close instructions are fully supported.)

  * Interactively in the DBMS logon form. The logon form only appears when you have specified a question mark as one or more of the elements of the logon path specification. 

  * With the following assignment in the assignment file: 

$PathName =ORA:{Database}|{UserName}|{Password} 

The database specification is interpreted by Oracle, not by Uniface. The database can specify one of the following: 

  * An Oracle two-task communication connector supplied with Oracle. For example, the Pipe connector on Unix or the Mailbox connector on Alpha OpenVMS. 

  * An SQL*Net database specification. 

See your Oracle documentation for more information on the syntax of the database specification. 

The following are different ways in which you can provide user name and password information: 

  * Specify both the user name and password. 

  * Specify the user name, or the password, or both, as a question mark. The Uniface Logon form appears allowing you to enter the missing information. 

  * Specify neither user name nor password. In this case, Uniface attempts an automatic logon (also known as default logon, or OPS$ logon). This means logging on to Oracle using the operating system user identification. Oracle supports automatic logon on some platforms. Whether Oracle supports automatic logon when using SQL*Net depends on the SQL*Net protocol. See your Oracle documentation for more information. 

Specifying a user name without a password, or specifying a password without a user name is not valid. If you do this, the ORA connector will generate the following error: 

    Oracle connector Error [-24]:
    user name without password, or password without user name specified.

This error also occurs if you enter an empty user name or password when the DBMS Logon form pops up. 

## Connector Options Affecting Logon Paths

If the [disable precompiler connect](disable_precompiler_connect.md "Use OCI instead of precompiler interface for first logon path.") connector option is set, Uniface only creates independent non-default connections using the OCI, thereby allowing user-defined 3GL to create the default connection with the precompiler interface. 

## Loss of Connection

The ORA connector returns -9 in $procerror or $status for the following errors:

  * ORA-00028 your session has been killed 

  * ORA-03113 end-of-file on communication channel 

  * ORA-03114 not connected to ORACLE 

## Example: Logon Path to Default Database

$ORA = ORA:|scott|tiger

This specifies a logon path to the default database, using the default communication connector. The user is scott and the password is tiger. The mechanism for identifying the default database and default communication connector are specific to the operating system. For example, on Unix, the environment variable TWO_TASK, or the combination of Oracle_HOME and Oracle_SID is used. 

See your Oracle documentation for more information. 

## Example: Logon Path to Default Database with Pipe Connector

$ORA = ORA:P:|scott|tiger

This specifies a logon path to the default database, using the Oracle two-task Pipe connector (Unix). 

## Example: Logon Path to Default Database with Mailbox Connector

$ORA = ORA:2:|scott|tiger

This specifies a logon path to the default database, using the Oracle Mailbox connector (Alpha OpenVMS). 

## Example: Logon Path to Default Database with TCP Connector

$ORA = ORA:t:amsterdam:finance|scott|tiger

This specifies a logon path to the finance database on TCP/IP host amsterdam, using the SQL*Net TCP/IP connector. 

The syntax is confusing because both Oracle and Uniface use the colon (:) as a special character. In this example, the database specification interpreted by Oracle is t:amsterdam:finance.

The equivalent user ID string with Oracle tools for this example is: 

scott/tiger@t:amsterdam:finance

This complicated user ID string shows that it is probably not a good idea to expect the end user to enter database specifications in the DBMS logon form. Define the database specification in the assignment file, or use the Oracle environment variable TWO_TASK. Depending on your operating system, Oracle can also support an alias mechanism to define the database specifications in a configuration file or environment variable. 

## Example: Logon Path to Default Database with SQL*Net

$ORA = ORA:finance|scott|tiger

This specifies a logon path using SQL*Net. The database specification finance must be defined in an SQL*Net configuration file called TNSNAMES.ORA. 

$ORA = ORA:|?|?

This assignment causes Uniface to display the logon form when the path $ORA is referenced. The end user can specify the user name and password but is not allowed to enter a database specification. 

$ORA = ORA:||

This assignment is equivalent to not assigning $ORA at all; it specifies an automatic logon to the default database. The logon form will not display, but Uniface attempts an automatic logon to Oracle when Oracle is configured to allow automatic logons. 

**Subtopics**

  * [Using Oracle for the Repository](ORACLE_DRIVER_ASSIGN_SUPPORT.md)  

  * [Lightweight Sessions](ORACLE_lightweightSessions.md)  

**Related Information**  

[Database Access](dbmsAccess.md "Uniface automatically opens the DBMS when a read or write Proc statement is issued. The path and logon details for the specific database \(or databases\) can be provided in an assignment file, a command line instruction, or in open Proc instruction.")

Paths and Path Assignments

[open](open.md "Open the specified DBMS or path, or connect to the Uniface Router.")

[close](close.md "Log off from the specified path or from all paths.")

[$procerror](procerror.md "Return the reason for an error in Proc execution.")