[📋 Table of Contents](../toc.md)

---

# [paths]

The [paths] section specifies the locations of various software components. 

## Settings

Table 1. Path Settings Settings |  Description  
---|---  
[HelpDir](HELPDIR.md "Specifies the location where the online documentation is located. Applicable only for HTML or .hlp.") |  Specifies the location of online documentation. Applicable only for HTML or .hlp files, but not for .chm.  
[JAVASCRIPT](JAVASCRIPT.md "Logical defining the location of JavaScript files for dynamic server pages during development.") |  Specifies the location where JavaScript files are generated during compilation.  
[Images](IMAGES.md "Specifies the name of the directory where image files are stored. You can specify more than one directory by using a comma-separated list.") |  Specifies the location of image files. You can specify more than one directory by using a comma-separated list.   
[WorkDir](WORKDIR.md "Specifies the name of the working directory during the Uniface session.") |  Specifies the name of the working directory during the Uniface session.   
  
Table 2. USYS Path Logicals Logical |  Description  
---|---  
USYSINS: |  Full path specification of the Uniface installation directory, for example: D:\Uniface\Uniface 9.7.  
USYSADM: |  Full path specification of the \adm directory containing assignment and initialization files. Both the \common and \uniface subdirectories contain an \adm directory.  
USYSBIN: |  Full path specification of the USYSINS:\common\bin directory containing executables and libraries.  
USYSCOM: |  Full path specification of the Uniface USYSINS:\common directory.  
USYSUNIFACE: |  Full path specification of the USYSINS:\uniface product directory, which contains the Uniface application files  
USYS |  Full path specification of the USYSINS:\common\usys (Uniface system) directory for the application.   
USYSxxx |  User-defined logical to define a specific directory for a Uniface application, for example, USYSMYFILES.  
  
## USYSxxxx Settings

Any setting beginning with USYS, including a user-defined setting, can be used as a prefix in a path specification in Proc or in an assignment file. The way in which these logicals are defined depends on the platform:

  * Windowssettings in the [paths] section of usys.ini, or environment variables

  * Windows Mobileregistry settings 

  * Unix and iSeriesenvironment variables 

  * OpenVMSlogicals 

The [PATHS] section in UnifaceInstallDir\common\adm\usys.ini defines a number of USYS paths:

     [paths]
    helpdir=D:\Uniface\Uniface97\common\doc\help
    usys=D:\Uniface\Uniface97\common\usys
    usysbin=D:\Uniface\Uniface97\common\bin
    usysins=D:\Uniface\Uniface97
    usyscom=D:\Uniface\Uniface97\common
    usysuniface=D:\Uniface\Uniface97\uniface
    javascript=D:\Uniface\Uniface97\uniface\webapps\uniface\dspjs
    usysadm=D:\Uniface\Uniface97\common\adm

Some of these settings are used in the idf.asn assignment file to establish the location of files required by the Uniface Development Environment.

     [FILES]
    usys:idf.aps            usysuniface:components\idf.aps
    
    usys:uu*.frm            usysuniface:components\uu*.frm
    usys:uu*.svc            usysuniface:components\uu*.svc
    
    ...

**Related Information**  

[USYS Path Logicals](USYS_PathLogicals.md "USYS path logicals can be used in assignment files and Proc to direct files to specific locations, without having to explicitly specify the complete path each time.")