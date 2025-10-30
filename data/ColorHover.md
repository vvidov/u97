[📋 Table of Contents](../toc.md)

---

# Hover Background Color

The Hover Background Color property defines the color of a tab or panel button when the mouse hovers over it.

Attribute |  Description  
---|---  
Physical Property Name|  BackColorHover  
Property Type|  string  
Dynamic?|  Yes  
Default value|  None  
Valid value|  A web color name, system color name, or an RGB hexadecimal number (prefixed by a hash mark). (Decimal RGB colors are not supported.) For more information, see Standard Colors.   
  
## Description

To provide more visual feedback about the mouse cursor location, you can define a color for the tab or button when the mouse cursor rest on it. 

## TabEx Widget

For the TabEx widget, it is only applicable if the Tab Colors property has a color value. This is most useful if you have defined a single color for all the tabs using Tab Colors, rather than a list of different colors.

## Example: Setting Active and Hover Tab Colors 

The following code example builds a list of the tab color properties and assigns them to the TAB field:

     vProperties = "" ; string variable to contain the list of widget properties 
    vProperties = "" ; string variable
    putitem/id vProperties,"tabcolors","lightsteelblue1"
    putitem/id vProperties,"backcolorselect","lightgoldenrod"
    putitem/id vProperties,"backcolorhover","lightyellow1"
    $fieldproperties(TAB) = vProperties

The resulting widget shows the General tab is active, but the mouse cursor is over the Presentation tab, so its color is light yellow:

Figure 1. Active and Hover Tab Colors  
![Colored tab strip showing different colors for the active tab and the hovered tab](../images/tabstrip_colorsuite.png)

## Panels

For panels, this property can only be set in the usys.ini file. For example:

     ;usys.ini
    [application]
    Panel = upanel(backcolorhover=lightyellow1)
    
    [upi]
    ButtonStyle=9

## Applies To

  * TabEx
  * Panels

**Related Information**  

Tab Colors