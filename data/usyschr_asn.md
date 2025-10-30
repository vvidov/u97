[📋 Table of Contents](../toc.md)

---

# usyschr.asn

The usyschr.asn file contains default widget settings for the character mode interface. 

Type| Value  
---|---  
Default location: | UnifaceInstallDir\uniface\adm  
  
## Description

The file contains the following settings: 

    ; logical to physical widget mapping
    [WIDGETS]
    EditBox=ueditbox
    CheckBox=ucheckbox
    RadioGroup=uradiogroup
    DropDownList=udropdownlist
    ListBox=ulistbox
    CommandButton=ucmdbutton

**Related Information**  

[Assignment Files](Assignment_file.md "A Uniface assignment file contains one or more assignment settings, which determine the environment of a Uniface application and control aspects of its behavior. Assignment settings can determine the location of application resources and servers, set environment variables, define application logicals, and set Uniface system settings to influence runtime behavior.")

[Configuration Settings: Assignment](Assigment_settings_IS.md "Assignment files contain several types of assignment that define the environment for a Uniface application. These assignments include path assignments, DBMS assignments, and system settings.")