[📋 Table of Contents](../toc.md)

---

# Display

Sets the component instance to display-only.

Attribute | Value  
---|---  
Physical Property Name| DISPLAY  
Property Type| boolean  
Dynamic?| Y  
Default value|    
  
## Description

When a form instance is display-only data cannot be modified using structure editor functions. It is still possible to modify data with Proc statements, but this is not recommended since it makes maintaining the form more difficult. 

For example, the following statement starts a display-only form: 

    $1 = $1 + 1
    newinstance "MYFORM", "MYFORM%%$1", "DISPLAY=TRUE"

Using the /display switch on the run statement is equivalent to setting the property DISPLAY=TRUE for the form.