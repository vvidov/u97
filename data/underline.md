[📋 Table of Contents](../toc.md)

---

# Bottom Line

If enabled, displays the field with an underline rather than a frame border.

Attribute |  Value  
---|---  
Physical Property Name| BottomLine  
Property Type| uboolean  
Dynamic?| Yes  
Default value| False  
  
Figure 1. Bottom Line Enabled in Mobile Application  
![Graphical content.](../images/underline.gif)

When Bottom Line is enabled in the Widget Properties dialog, the Frame and 3D properties are disabled .

In the .ini file or in Proc (fieldproperties), it is possible to set any combination of Frame, 3D and Bottom Line, but the following rules then apply:

  * If Frame=true, Bottomline is treated as false

  * If Frame=false, 3D is treated as false

  * If BottomLine=true and 3d=true, then BottomLine is treated as false. 

## Applies to

  * [Color Box](ColorBox.md "The color box widget enables you to enter a color as a color name or RGB value.")

  * [Color List](ColorList.md "The color list widget displays a list of system or Web colors for selection.")

  * [Combo Box](Combo_box.md "The combo box widget that allows users to select one item from a previously defined list, or enter their own data instead.")

  * [Drop-Down List](Drop_down_list.md "The drop-down list widget allows the user to select one value from a list of alternative choices.")

  * [Edit Box](Edit_box.md "The edit box widget represents a text field and can be used to display and enter data.")

  * [List Box](List_box.md "The list box widget represents a field as a permanently open list of possible values, of which one or more can be selected.")

  * [Output Box](outputBox.md "The Output Box widget displays streaming text data. The data may come from a specified Output Channel, or be explicitly added. By default, it does not listen to any channel.")

  * [Rich Edit Box](RichEditBox.md "The rich edit box widget that enables you to edit and store rich text, including font and color attributes, as RTF.")

  * [Spin Button](Spin_button.md "The spin button widget displays an integer or floating point value, and allows users to increase or decrease the value by a specified increment.")