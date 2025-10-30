[📋 Table of Contents](../toc.md)

---

#  BorderColorLocked

Color of the panel button border when the button stays depressed. 

Attribute  |  Value   
---|---  
Physical Property Name  |  BorderColorLocked  
Property Type  |  String   
Dynamic?  |  No   
Default  |  None   
Valid Values  |  A web color name, system color name, or an RGB hexadecimal number (prefixed by a hash mark). (Decimal RGB colors are not supported.) For more information, see Standard Colors.   
  
## Description

The BorderColorLocked property can only be set in the .ini file. For example:

     ;usys.ini
    [application]
    panel=upanel(backcolor=blue;backcolorlocked=white;BorderColorLocked=red)

## Applies To

Panels