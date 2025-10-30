[📋 Table of Contents](../toc.md)

---

# Paths Available After Installation

After you have installed Uniface, a number of paths are automatically available.

Table 1. Paths Available after Installation Path  |  Description   
---|---  
DBMS, Network, and GUI Paths   
$xyz  |  A default path, such as $SYB, $TCP   
$INS_ xyz  |  An installation path, such as $INS_SYB, $INS_TCP   
Repository Paths  
$DEF  |  Path to the DBMS chosen as the default at installation.   
$IDF  |  Path to the DBMS containing the application model DICT of the Repository .   
$SYS  |  Path to the DBMS containing the application models PRINTER and SYSENV of the Repository   
$UUU  |  Path to the DBMS containing the application model TEXT of the Repository   
Runtime Paths  
$SRU  |  Path to the remote server used for executing Uniface service and report components   
$RES |  Path to the deployed runtime objects.  
|   
Development Paths  
$RSO |  Path to runtime objects under development. This can be to resource files located on the file system (as specified in the $RESOURCES_OUTPUT assignment setting), or to various files and repository tables (component files, DOL and URR files, UOBJ and ULANA repository tables).  

**Related Information**  

[Resources Output Path ($RSO)](CompiledObjectsStorage.md "The location of runtime objects under development is provided by the resources output path \($RSO\). This can be to the file system, or to a mixture of file system and Repository tables.")

[Resources Deployment Path ($RES)](RESpath.md "The resources deployment path \($RES\) is a logical path on which deployed runtime objects are found. By default, $RES points to the UAR files listed under the \[RESOURCES\] section of the assignment file.")