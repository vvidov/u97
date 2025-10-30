[📋 Table of Contents](../toc.md)

---

# Uniface Files and Executables

During installation, a large number of files and executables are installed. Some of the most important are described here.

Assignment  
---  
[dbms.asn](dbms_asn.md)| The dbms.asn file is a basic assignment file containing the DBMS assignment settings.   
idf.asn| The idf.asn file contains settings specific for the Uniface Development Environment.   
urmon.asn|  Assignment file for the Uniface Router Monitor. You can use the urmon.asn file to specify settings that relate to the Uniface Router Monitor.   
urouter.asn| Assignment file for the Uniface Router. You can use the urouter.asn file to specify settings, paths to connectors, and Uniface Server environment definitions, such as USTs.   
usys.asn|  Every Uniface application looks for global assignments in a file called usys.asn in the USYSADM: (\adm) subdirectory of the Uniface installation directory.   
usyschr.asn|  The usyschr.asn file contains default widget settings for the character mode interface.   
[wasv.asn](asv_asn.md)|  The wasv.asn file is a basic assignment file for the Web Application Server.   
Configuration  
psdef.txt| The psdef.txt file is a configuration file for PostScript printing on Unix platforms.   
web.xml|  Configuration file of the web application.   
Executable  
pathscrambler.exe| The pathscrambler.exe executable takes an assignment file, text string, or path definition as input, and returns an assignment file or string in which specific data is encrypted and/or encoded. The returned file or string is used to obfuscate sensitive information in Uniface assignment files, Java Servlet settings, an the Proc open command.   
udeploy| Executable for the Uniface Deployment Utility, located in the USYSBIN:(\bin) subdirectory.   
umsgutil.exe| Command line interface to the Message Utility   
urm| Executable for the Uniface Resource Manager, a command line utility for creating and manipulating Uniface archive files and other resources, files and DBMS tables.   
urmon|  Executable file for the Uniface Router Monitor.   
urouter|  Executable file for the Uniface Router.   
urouter.sh| Unix script for starting the Uniface Router.   
userver| Executable for the Uniface Server, located in the USYSBIN: (\bin) subdirectory.   
DLL  
uComDrv.dll and uComSkl.dll| DLLs that provide COM support on Intel-based platforms   
upostmsg.dll| Implementation of the Message Utility. Applications can call this API directly.   
Initialization  
insunis|  When you install Uniface on Unix, the installation program generates a shell script called insunis (or insunis.com on OpenVMS) that defines Unifaces environment variables.   
userver.template| Generic DCL script used to generate actual DCL scripts for starting the Uniface Server on OpenVMS.   
usys.ini|  The usys.ini file is the default initialization file for Uniface applications.   
Other  
wrd.jar| The wrd.jar file is a Java archive containing the Uniface servlets.   
Readme  
readme.txt|  The readme.txt file contains specific information for your system, such as available drivers, installation and configuration requirements and restrictions, product enhancements, and other pertinent information.   
Utilities  
unimsg.ocx|  The unimsg.ocx file is the ActiveX component that allows you to access the Message Utility.