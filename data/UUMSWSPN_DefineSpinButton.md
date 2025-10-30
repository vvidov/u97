[📋 Table of Contents](../toc.md)

---

# Define Spin Button Properties

Define the properties of the spin button. 

For information on the spin button widget, see [Spin Button](Spin_button.md "The spin button widget displays an integer or floating point value, and allows users to increase or decrease the value by a specified increment.").

## Properties

Table 1. Spin Button Widget Properties Property |  Physical name |  Dynamic?  
---|---|---  
[3-D Effect](3D_3DEffect.md "Indicates whether a 3D effect is applied to a frame around the widget at run time.") |  3D |  No  
[Acceleration](Accel_Acceleration.md "Rate at which the value of the spin button is incremented, expressed as a percentage.") |  Accel |  Yes  
[Attach to Window Border](ATTACH_AttachToWindowBorder.md "The Attach to Window Border \(Attach\) widget property attaches the widget \(or area frame\) to one or more form window borders or split bars at runtime. This allows the element to be resized or moved when the window is resized or a split bar moved.") |  Attach |  Yes   
[Auto Select](AUTOSELECT_AutoSelect.md "Specify whether the text in the widget is selected when the field gets focus.") |  AutoSelect |  Yes  
[Background Color](BACKCOLOR_BackgroundColor.md "The Background Color \(BackColor\) property determines the color to use as the background of the object.") |  BackColor |  Yes  
[Dimmed Background Color](DimmedBackColor_BackgroundDimming.md "Determines whether the background color of the widget is changed when the field syntax is DIM, so the field cannot get focus or be edited.") |  DimmedBackColor |  Yes  
[Bottom Line](Underline.md "If enabled, displays the field with an underline rather than a frame border.") |  BottomLine |  Yes   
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
[Tool Tip Text](ToolTipText.md "The Tool Tip Text property specifies the text to be displayed when the cursor hovers over the widget.") |  ToolTipText |  Yes  
[Widget Font](FONT_WidgetFont.md "The Widget Font \(Font\) property determines the font used to display the text in this widget.") |  Font |  Yes  
|  [AttachMargin](AttachMargin.md "Size of the margin, on all sides of the widget, when it is attached to at least one window border.") |  Yes  
|  [PopupRect](PopupRect.md "Defines a rectangle to use as an anchor for a popup form, in character cells or pixels.") |  Yes