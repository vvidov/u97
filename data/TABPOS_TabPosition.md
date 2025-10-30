[📋 Table of Contents](../toc.md)

---

# Tab Position

The Tab Position widget property determines where the tab strip is located. 

Attribute |  Value  
---|---  
Physical Property Name| TabPos  
Property Type| uchoice  
Dynamic?| No for utab; Yes for utabex  
Default value| Top  
Value |  Description  
---|---  
Top|  Displays tabs at the top of the widget   
Bottom|  Displays tabs at the bottom of the widget.  
Left|  Displays tabs at the left side; not supported by utabex  
Right|  Displays tabs at the right side; not supported by utabex  
  
## Description

The Tab Position property is available on both the basic and extended tab widgets (utab and utabex, respectively), but the behavior differs:

  * On the utab widget, the property is primarily intended for forms that run on Windows Mobile platforms. On Windows desktop settings, support for the bottom, left, and right values is limited. 

  * On the utabex widget, both the top and bottom values are fully supported on both desktop and mobile systems, but the right and left values are not.

## Windows Desktop Limitations

Windows desktop systems have limited support for tabs that are positioned at the bottom, or to the right or left, especially when themes are used. In this case, the Uniface tabs are displayed using the specified theme and in the correct position, but the following limitations apply:

  * If the tab widget is utab, and Tab Position is set to Bottom, the active tab has a line at the top of the tab, instead of being seamlessly joined to the content. 

  * If Tab Position is set to Left or Right:

    * When the mouse cursor is positioned over an inactive tab, the tab color does not change.

    * Scroll buttons are not supported.

These are Windows-related issues that Uniface has no control over.

## Applies to

  * Tab

  * [TabEx](TabEx.md "The TabEx widget is a container for non-modal forms that overlay each other as they are made active. Each contained form is represented as a tab. The TabEx widget is highly customizable, allowing extensive control over the appearance and behavior of the tabs.")