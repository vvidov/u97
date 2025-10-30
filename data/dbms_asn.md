[📋 Table of Contents](../toc.md)

---

# dbms.asn

The dbms.asn file is a basic assignment file containing the DBMS assignment settings.

Type| Value  
---|---  
Default location: | UnifaceInstallDir\common\adm  
  
## Description

The dbms.asn file is included by other basic assignment files such as idf.asn and wasv.asn. It is created during installation of Uniface. You must modify the file to suit your own environment.

    ; Sample database assignment file
    [DRIVER_SETTINGS]
    SOL U3.5
    SEQ     U1.0
    SYB U2.b
    USYS$SYB_PARAMS = charset ISO_1
    ...
    [PATHS]
    $SOL SOL:nmpipe sampledb:|uniface|nine
    $SYB SYB:sampledb.uniface|uniface|nine
    $SYS $SOL
    $UUU $SYS
    $IDF $SYS
    $DEF $SYS

## Example: iSeries

    [DRIVER_SETTINGS]
    DB2     U3.0
    USYS$DB2_PARAMS  segmented fields:off
    
    [PATHS]
    ; In the DB2 path below, replace RDBDIRE by the name of the local
    ; relational database. Use WRKRDBDIRE to obtain this name.
    ; Also replace LIBRARY with the name of the collection that the userver
    ; should use by default. Specify a username and password if you need
    ; the DB2(3.0) driver to run in Server mode, otherwise it runs in
    ; Normal mode. See the DB2 Connector information in the Uniface Library 
    ; for more information about Server mode.
    
    $DB2 = DB2:RDBDIRE:LIBRARY||
    $SYS    $DB2
    $UUU    $SYS
    $IDF    $SYS
    $DEF    $SYS

**Related Information**  

[Assignment Files](Assignment_file.md "A Uniface assignment file contains one or more assignment settings, which determine the environment of a Uniface application and control aspects of its behavior. Assignment settings can determine the location of application resources and servers, set environment variables, define application logicals, and set Uniface system settings to influence runtime behavior.")

Paths and Path Assignments

[[DRIVER_SETTINGS]](_DRIVER_SETTINGS__1B9CD354671215F8CAC4363E06C05BBE.html "The \[DRIVER_SETTINGS\] section specifies the connector version and connector options for database parameters. The options available depend on the connector in use.")

[[PATHS]](_PATHS__B0236B10C625722C3F49EB784E470F60.html "Settings in the \[PATHS\] section direct paths to DBMS, network, or GUI connectors. Path assignments can include path-to-connector assignments and path-to-path assignments.")