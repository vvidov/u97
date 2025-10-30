[📋 Table of Contents](../toc.md)

---

# idf.asn

The idf.asn file contains settings specific for the Uniface Development Environment.

Type| Value  
---|---  
Default location: | UnifaceInstallDir\uniface\adm  
  
## Description

The idf.asn file includes the dbms_deployment.asn file for path-to-database redirections, which, by default, point to the SQLite development database.

To create your own development environment, include this assignment file in a local assignment file, redefine database redirections to your own development database, and use this assignment file with IDF. 

![Note icon](../images/note_icon.gif)Note: The idf.asn differs per Uniface version. It is good practice not to modify it, but only to include it in your local development assignment files.

## Example: idf.asn

This example shows a typical local development assignment file. It includes usysadm:idf.asn making the settings available required for use of the Uniface Development Environment. After inclusion of usysadm:idf.asn, paths to databases are redefined overwriting any default definitions, and local file indirections are defined.

     ; myidf.asn
    ; used with command line: idf.exe /asn=myidf.asn
    
    [SETTINGS]
    ; My local settings:
    $variation = system_library
    $putmess_log_file = myidf.log
    $trc_start = myidf_trace.log
    $SEARCH_RESOURCES = resources_first
    
    ; Include IDF specific settings:
    #file usysadm:idf.asn
    
    [RESOURCES]
    ;Locate components required for the idf
    usys:uidf_updates_1.uar
    usys:uidf.uar
    
    [PATHS]
    ; Overwrite with my own paths:
    DBMS        SLE:D:\Uniface\UnifaceData\project\dbms\usys.db
    $DBMS_DEF   SLE:D:\Uniface\UnifaceData\project\dbms\userdata.db
    
    $SYS    $DBMS
    $UUU    $DBMS
    $IDF    $DBMS
    $DEF    $DBMS_DEF
    
    [FILES]
    ; Overwrite with my own versions of udesc.urr and uobj.dol:
    usys:uobj.dol = uobj.dol
    usys:udesc.urr = udesc.urr
    ; Redirect Uniface files via the [RESOURCES] section:
    usys:*.* = $RES:*.*
    ; Redirect my own files via the $RESOURCES_OUTPUT location:
    *.* = $RSO:*.*
    
    ; End

## Example: idf.asn for Web Development

This example shows an assignment file that provides a basic configuration for developing and testing a Uniface Web application. 

In the [SETTINGS] section, the setting $TEST_MODE_COMPONENTS is specified to force server pages to be reloaded on every request. 

In the [FILES] section, indirections show that a local variation of uobj.dol, udesc.urr, and userver.aps are used. Similar indirections should be made in the assignment file of the WebApplication server. All files, run-time used by the WebApplication server, are stored in the directory c:\wasvenv.

     ; idf.asn
    [SETTINGS]
    ; My local settings:
    $putmess_log_file = myidf.log
    $trc_start = myidf_trace.log
    $search_descriptor = dbms_first
    $search_object = dbms_first
    $test_mode_components
    ; Include IDF specific settings:
    #file usysadm:idf.asn
    
    [PATHS]
    ; Overwrite with my own paths:
    $SOL = SOL:nmpipe SOLID:|user|pasword
    $IDF = $SOL
    $UUU = $SOL
    $SYS = $SOL
    $DEF = $DEF
    
    [FILES]
    ; Overwrite with my own versions of udesc.urr, uobj.dol, and userver.aps:
    usys:uobj.dol = c:\wasvenv\uobj.dol
    usys:udesc.urr = c:\wasvenv\udesc.urr
    usys:userver.aps = c:\wasvenv\userver.aps
    ; Redirect Uniface files:
    usys:*.* = usys:*.*
    ; Redirect my own files:
    *.usp = c:\wasvenv\*.usp
    *.hts = c:\wasvenv\*.hts
    *.svc = c:\wasvenv\*.svc

**Related Information**  

[Assignment Files](Assignment_file.md "A Uniface assignment file contains one or more assignment settings, which determine the environment of a Uniface application and control aspects of its behavior. Assignment settings can determine the location of application resources and servers, set environment variables, define application logicals, and set Uniface system settings to influence runtime behavior.")

[Configuration Settings: Assignment](Assigment_settings_IS.md "Assignment files contain several types of assignment that define the environment for a Uniface application. These assignments include path assignments, DBMS assignments, and system settings.")