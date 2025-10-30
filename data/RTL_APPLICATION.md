[📋 Table of Contents](../toc.md)

---

# $RTL_APPLICATION

Set the orientation of the application, its forms, fields, and reports in test mode and at deployment. 

$RTL_APPLICATION

## Defaults

Assignment file: | Any application assignment file  
---|---  
Section: | [SETTINGS]  
Default value: | None  
  
## Description

$RTL_APPLICATION lets you determine the default orientation of objects in an application, its forms, fields and reports. 

When you develop right-to-left Uniface applications, the layout of forms with their menus and screen messages is left to right. When this assignment setting is used, what is developed as a left-to-right application will run in the right-to-left mode. In effect, a form and all its contents displayed at run time or in test mode, looks like the mirror image of the form that was created in the Development Environment. This is called mirroring. 

Fields will automatically have right-to-left functionality. To change this behavior see the description of $RTL_FIELDS. 

**Related Information**  

$RTL_FIELDS

Types of Character Sets

[Direction](direction_Direction.md "Text orientation to use in the field or window")