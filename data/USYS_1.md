[📋 Table of Contents](../toc.md)

---

# USYS

Specifies the name and location of the Uniface system directory. 

USYS=DirectoryPath

Default value:  |  UnifaceInstallDir\common\usys  
---|---  
File section:  |  [[paths]](_PATHS__785342FA532BCBD24FFA020DB6AED279.html "The \[paths\] section specifies the locations of various software components.")  
  
## Description

If this cannot be resolved, the default is the current directory. Some Uniface files are assumed to be in the USYS subdirectory, but can be moved to a different location by adding an entry to usys.asn. These files include the UOBJ and USYSANA tables, the Uniface run-time forms, and all Uniface forms.