[📋 Table of Contents](../toc.md)

---

# usys.asn

Every Uniface application looks for global assignments in a file called usys.asn in the USYSADM: (\adm) subdirectory of the Uniface installation directory. 

Type| Value  
---|---  
Default location: | UnifaceInstallDir\common\adm  
  
## Description

Uniface uses the assignments from the usys.asn file, along with any local assignments that it can locate, to create its internal assignments file. The global assignments should be designed to serve all applications as a fall-back for objects that are not assigned locally. 

The usys.asn file is not automatically read by all applications in the Uniface installation. It must be included in the application assignment file using #file. For example:

     #file C:\Progam Files\Uniface\Uniface97\common\adm\usys.asn

**Related Information**  

[Assignment Files](Assignment_file.md "A Uniface assignment file contains one or more assignment settings, which determine the environment of a Uniface application and control aspects of its behavior. Assignment settings can determine the location of application resources and servers, set environment variables, define application logicals, and set Uniface system settings to influence runtime behavior.")

[Configuration Settings: Assignment](Assigment_settings_IS.md "Assignment files contain several types of assignment that define the environment for a Uniface application. These assignments include path assignments, DBMS assignments, and system settings.")