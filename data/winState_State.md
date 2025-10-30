[📋 Table of Contents](../toc.md)

---

# state

Sets the state of the form window. 

Attribute | Value  
---|---  
Physical Property Name| state  
Property Type| String  
Dynamic?| Y  
Default value| NORMAL  
Representation | Description  
---|---  
NORMAL| Restore the form window to the position and size it had before it was maximized or minimized (Default)   
MAXIMIZED| Maximize the form  
MINIMIZED| Minimize the form  
CENTERED| Center the form relative to its parent's window  
  
## Description

If you set any of the position and size property values, the window state is forced to NORMAL, even if the state was MAXIMIZED or MINIMIZED. 

In case of conflicting values, setting state takes precedence over setting position and size properties.

Use $windowproperties to set state