[📋 Table of Contents](../toc.md)

---

# Active Tab Line Color

The Active Tab Line Color widget property displays a line of the specified color at the bottom of the active tab.

Attribute |  Value  
---|---  
Physical Property Name|  ActiveTabLineColor  
Property Type|  String  
Dynamic?|  Yes  
Default|  None  
Valid Value|  A web color name, system color name, or an RGB hexadecimal number (prefixed by a hash mark). (Decimal RGB colors are not supported.) For more information, see Standard Colors.   
  
## Description

The Active Tab Line Color property provides an alternative way to highlight the current tab. When a valid color is specified for this property, a colored tab line, 2 pixels wide, is displayed under the active tab. (If the given value is invalid, setting this property has no effect.)

The Active Tab Line Color can be used to set the line color under an active tab, but only if it contains text. It is not applicable if an image is defined for the tab.

It is especially useful if you have specified one or more Tab Colors. In this case, the active tab is not highlighted in any way, so setting Active Tab Line Color provides a way to do so. 

It can also be useful when you have specified a Tab Line Color, which displays a line underneath all the tabs. Setting Active Tab Line Color displays a line inside the active tab, just above the tab line. 

## Applies To

TabEx

**Related Information**  

Tab Line Color