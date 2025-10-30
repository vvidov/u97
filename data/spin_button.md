[📋 Table of Contents](../toc.md)

---

# Spin Button

The spin button widget displays an integer or floating point value, and allows users to increase or decrease the value by a specified increment. 

Characteristic |  Description  
---|---  
Logical Widget Name: |  SpinButton  
Physical Widget Default Definition:  |  uspinbutton(font=editfont;autoselect=on;dimmedbackcolor=off)  
Standard Triggers: |  Value ChangedSee Trigger Activation  
Extended Triggers: |  None  
Supported in Grid? |  Yes  
  
## Description

A spin button displays a numeric value with two arrow buttons next to the value. Clicking the up-arrow (or the right-arrow for horizontal orientation) increases the value by a specified increment value up to the maximum value. Clicking the down-arrow (or left-arrow) decreases the value by the same increment value down to the minimum value. You can also edit the value displayed. 

The spin button widget has the following restrictions:

  * It must be assigned to a numeric or floating-point data type. Only integers and floating point numbers are allowed in the value fields.

  * If the data type is numeric, the maximum integer value is 2,147,483,647 and the minimum integer value is -2,147,483,648.

  * On Microsoft Windows, the decimal separator depends on the Windows Decimal symbol setting.

  * You cannot use a decimal grouping character (. or ,) to set off thousands decimal places; for example,123,456 is not allowed.

  * Field layout is not supported.

  * This widget is not supported in character mode. It is mapped to a text field.

Spin buttons are supported in the Grid widget.

## Trigger Activation

If you use the arrow buttons to increase or decrease the value in a spin button, Uniface activates the Value Changed trigger with each new value. If you hold down one of the arrow buttons (causing the spin button to cycle through a range of possible values), Uniface activates the Value Changed trigger when the arrow button is released. 

If you enter a value in a spin button, Uniface activates the Value Changed trigger immediately, unlike some other widgets that activate the Value Changed trigger only when you leave a field. 

## Widget Properties

Table 1. Spin Button Widget Properties Property |  Physical name |  Dynamic?  
---|---|---  
[3-D Effect](3D_3DEffect.md "Indicates whether a 3D effect is applied to a frame around the widget at run time.") |  3D |  No  
[Acceleration](Accel_Acceleration.md "Rate at which the value of the spin button is incremented, expressed as a percentage.") |  Accel |  Yes  
[Attach to Window Border](ATTACH_AttachToWindowBorder.md "The Attach to Window Border \(Attach\) widget property attaches the widget \(or area frame\) to one or more form window borders or split bars at runtime. This allows the element to be resized or moved when the window is resized or a split bar moved.") |  Attach |  Yes   
[Auto Select](AUTOSELECT_AutoSelect.md "Specify whether the text in the widget is selected when the field gets focus.") |  AutoSelect |  Yes  
[Background Color](BACKCOLOR_BackgroundColor.md "The Background Color \(BackColor\) property determines the color to use as the background of the object.") |  BackColor |  Yes  
[Dimmed Background Color](DimmedBackColor_BackgroundDimming.md "Determines whether the background color of the widget is changed when the field syntax is DIM, so the field cannot get focus or be edited.") |  DimmedBackColor |  Yes  
Bottom Line |  BottomLine |  Yes   
[Delay](Delay.md "The time in milliseconds between the user clicking a button and the start of the autorepeat.") |  Delay |  Yes  
[Double-Click](DBLCLK_DoubleClick.md "Determines how Uniface reacts when the user double-clicks in this widget.") |  DblClk |  Yes  
[Foreground Color](FORECOLOR_ForegroundColor.md "The Foreground Color \(ForeColor\) property specifies the color to use as the foreground \(usually the text color\).") |  ForeColor |  Yes  
[Frame](FRAME_Frame.md "Determines whether a border is displayed around the widget at run time.") |  Frame |  No  
[Increment Value](Increment_IncrementValue.md "Amount by which the value in the spin button is increased each time it is clicked.") |  Increment |  Yes  
[Label Font](LABELFONT_LabelFont.md "Font for the label associated with this widget, and the tool tip text.") |  LabelFont |  Yes  
[Maximum Value](Maximum.md "Maximum value allowed for the widget") [Minimum Value](Minimum.md "Minimum value allowed for the spin button widget") |  These entries are not mapped to widget properties. They are mapped to minimum and maximum values in the ValRep list (as Minimum:Maximum).  For example:$valrep(NUMFLD)="-15:15" |  Yes  
[Mouse Pointer](Cursor.md "The Mouse Pointer \(Cursor\) widget property specifies the image to be used on mouse roll-over.") |  Cursor |  Yes  
[Orientation](Orientation.md "Orientation of the the widgetvertical or horizontal.") |  Orientation |  Yes  
[Repeat](Repeat.md "Repeat interval for autorepeat behavior, in milliseconds.") |  Repeat |  Yes  
Tool Tip Text |  ToolTipText |  Yes  
[Widget Font](FONT_WidgetFont.md "The Widget Font \(Font\) property determines the font used to display the text in this widget.") |  Font |  Yes  
|  [AttachMargin](AttachMargin.md "Size of the margin, on all sides of the widget, when it is attached to at least one window border.") |  Yes  
|  [PopupRect](PopupRect.md "Defines a rectangle to use as an anchor for a popup form, in character cells or pixels.") |  Yes   

**Related Information**  

ValRep List Syntax