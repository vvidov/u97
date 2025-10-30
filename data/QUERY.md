[📋 Table of Contents](../toc.md)

---

# Query

Sets the component instance to retrieve-only.

Attribute | Value  
---|---  
Physical Property Name| QUERY  
Property Type| UBOOLEAN  
Dynamic?| Y  
Default value| False  
  
## Description

When Query is set to True, data can be entered into the fields, but only for a retrieve profile. Any modifications to the data in the fields are ignored. When a store statement is executed, Write, Write Up, Delete, and Delete Up triggers are not activated, because the structure editor considers the data to be unmodified. 

![Caution icon](../images/caution_icon.jpg)Caution:

Do not use the QUERY=TRUE when running a form with the Keep Data in Memory property selected. 

For example, the following statement starts a retrieve-only form: 

    $1 = $1 + 1
    newinstance "MYFORM", "MYFORM%%$1", "QUERY=TRUE"

Using the /query switch on the run statement is equivalent to setting the property QUERY=TRUE for the form.