[📋 Table of Contents](../toc.md)

---

# DLL Name

Name of the DLL file

Attribute | Value  
---|---  
Physical Property Name| DLLNAME  
Property Type| single-line string  
  
## Description

If you specify the name of the DLL, it is automatically loaded by Uniface when needed. 

Alternatively, you can specify the DLL in the [USER_3GL] section of your assignment file. For example: 

    [USER_3GL]
    my3gl(function1,function2)
    other3gl.dll
    third3gl.dll /preload
    c:\my3gl\doit3gl(functionX)