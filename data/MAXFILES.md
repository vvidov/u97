[📋 Table of Contents](../toc.md)

---

# $MAX_FILES

Assign the maximum number of simultaneously open files. 

$MAX_FILES {=} Number

## Defaults

Assignment file: | client assignment files  
---|---  
Section: | [SETTINGS]  
Default value: | Depends on the operating system  
  
Table 1. Default ValuesOperating System | Default Value  
---|---  
Most Unix systems | 40   
OpenVMS | 25  
MS-DOS | 11   
  
## Description

$MAX_FILES defines the maximum number of files that can be open simultaneously. This value is particularly important for file management systems such as RMS.