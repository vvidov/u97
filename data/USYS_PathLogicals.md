[📋 Table of Contents](../toc.md)

---

# USYS Path Logicals

USYS path logicals can be used in assignment files and Proc to direct files to specific locations, without having to explicitly specify the complete path each time.

Table 1. USYS Path Logicals Logical |  Description  
---|---  
USYSINS: |  Full path specification of the Uniface installation directory, for example: D:\Uniface\Uniface 9.7.  
USYSADM: |  Full path specification of the \adm directory containing assignment and initialization files. Both the \common and \uniface subdirectories contain an \adm directory.  
USYSBIN: |  Full path specification of the USYSINS:\common\bin directory containing executables and libraries.  
USYSCOM: |  Full path specification of the Uniface USYSINS:\common directory.  
USYSUNIFACE: |  Full path specification of the USYSINS:\uniface product directory, which contains the Uniface application files  
USYS |  Full path specification of the USYSINS:\common\usys (Uniface system) directory for the application.   
USYSxxx |  User-defined logical to define a specific directory for a Uniface application, for example, USYSMYFILES.  
  
With the exception of user-defined USYSxxx, the values of these logicals are automatically set during the installation process. The way in which the logicals are defined and set depends on the platform:

  * Windowssettings in the [paths] section of usys.ini, or environment variables

  * Windows Mobileregistry settings 

  * Unix and iSeriesenvironment variables 

  * OpenVMSlogicals

USYS path logicals make it easier to redirect files, because the exact path need only be specified once. Files can then be directed to a location relative to that path by referencing the logical. 

For example, the usys.ini file for Uniface (located in the \uniface\adm subdirectory) specifies the USYSUNIFACE logical (among others):

     [paths]
    helpdir=D:\Uniface\Uniface97\common\doc\help
    usys=D:\Uniface\Uniface97\common\usys
    usysbin=D:\Uniface\Uniface97\common\bin
    usysins=D:\Uniface\Uniface97
    usyscom=D:\Uniface\Uniface97\common
    **usysuniface** =D:\Uniface\Uniface97\uniface
    javascript=D:\Uniface\Uniface97\uniface\webapps\uniface\dspjs
    usysadm=D:\Uniface\Uniface97\uniface\adm

The startup shell and other files required by the Uniface Development Environment are directed to a path that is relative to the Uniface product directory stored in the USYSUNIFACE logical:

     [FILES]
    usys:idf.aps            **usysuniface** :components\idf.aps
    
    usys:uu*.frm            **usysuniface** :components\uu*.frm
    usys:uu*.svc            **usysuniface** :components\uu*.svc
    qrcode.frm              **usysuniface** :components\qrcode.frm

**Related Information**  

[Uniface Directory Structure](unifaceAPSInstallDirsFiles.md "After installation, the Uniface product directory contains the software for the Uniface Development Environment, and the servers and connectors that support it and the applications you develop with it.")

[File Assignments and Redirection](Non_DBMS_assignments.md "Non-DBMS files can include Uniface application resource files \(such as UAR, DOL, URR, and XML files\) that Uniface controls, as well as non-Uniface files \(such as HTML files and text files\) that may be used by the application. Uniface finds these files using locations listed in the \[RESOURCES\] assignment file section, and/or by file assignments in the \[FILES\] section. File assignments in the \[FILES\] section can be used to redirect non-DBMS files to other locations.")

[Proc for File System Management](procForLocalFileSystems.md "Uniface provides Proc statements and functions for managing local files and directories")

[Initialization Settings and Files](InitializationSettingsandFiles.md "Initialization settings are primarily used to configure the user interface of a Uniface application on a specific platform. On Windows, they are defined in global initialization file called usys.ini. On other platforms, they are defined as environment variables \(or the equivalent logical or data area\). On all platforms, it is possible define a local initialization file for the application. Settings in the local file usually take precedence over those in the global file or environment variables.")

[[paths]](_PATHS__785342FA532BCBD24FFA020DB6AED279.html "The \[paths\] section specifies the locations of various software components.")