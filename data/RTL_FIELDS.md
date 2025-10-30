[📋 Table of Contents](../toc.md)

---

# $RTL_FIELDS

Set the position of the cursor in the field at deployment. For right-to-left applications only.

$RTL_FIELDS {=} {ON | OFF} 

## Arguments

  * ONposition the cursor to the right of the field. This is the default if no option is given or if the setting is omitted. 

  * OFFposition the cursor to the left of the field. 

## Defaults

Assignment file: | Any application assignment file  
---|---  
Section: | [SETTINGS]  
Default value: | ON  
  
## Description

$RTL_FIELDS determines the position of the cursor in the field at deployment only if $RTL_APPLICATION is also set. In this case, your application already works as if $RTL_FIELDS is ON. 

To change this, include $RTL_FIELDS in your assignment file and set it to OFF. 

The value of $RTL_FIELDS is overridden for a particluar field if the field layout Direction property is set. 

**Related Information**  

Types of Character Sets

[Direction](direction_Direction.md "Text orientation to use in the field or window")