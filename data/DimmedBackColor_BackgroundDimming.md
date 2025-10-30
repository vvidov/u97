[📋 Table of Contents](../toc.md)

---

# Dimmed Background Color

Determines whether the background color of the widget is changed when the field syntax is DIM, so the field cannot get focus or be edited. 

Attribute |  Value  
---|---  
Physical Property Name| DimmedBackColor  
Property Type| boolean  
Dynamic?| Yes  
Allowed in Grid| No  
Default value| True  
  
## Values

Value |  Description  
---|---  
True |  The background color is changed when the field is dimmed.  For the Combo Box and Drop-Down List widget, this is the system default dimmed color, which is normally grey. For other widgets, it is changed to the color of the parent entity or form.   
False |  The background color of the field is not changed when the field is dimmed.   
  
## Description

When a field is dimmed, which means that the field syntax is set to DIM, the text displayed (that is, the foreground color) is set to grey. The DimmedBackColor enables you to change the background color as well.

![Tip icon](../images/tip_icon.jpg)Tip: The default usys.ini file sets this property off, thereby overriding the default value for this property. To apply the default value, remove this property from the default widget definitions in the .ini file. 

## Applies To

  * [Color Box](ColorBox.md "The color box widget enables you to enter a color as a color name or RGB value.")
  * [Combo Box](Combo_box.md "The combo box widget that allows users to select one item from a previously defined list, or enter their own data instead.")
  * Drop-Down List
  * Edit Box
  * List Box
  * Spin Button