[📋 Table of Contents](../toc.md)

---

# Define Output Box Properties

Define the properties for this output box widget.

For information on output box widgets, see [Output Box](outputBox.md "The Output Box widget displays streaming text data. The data may come from a specified Output Channel, or be explicitly added. By default, it does not listen to any channel."). 

## Fields

Table 1. Output Box Properties Property |  Physical Name |  Dynamic?  
---|---|---  
[3-D Effect](3D_3DEffect.md "Indicates whether a 3D effect is applied to a frame around the widget at run time.") |  3D |  No  
[Attach to Window Border](ATTACH_AttachToWindowBorder.md "The Attach to Window Border \(Attach\) widget property attaches the widget \(or area frame\) to one or more form window borders or split bars at runtime. This allows the element to be resized or moved when the window is resized or a split bar moved.") |  attach |  Yes  
[Background Color](BACKCOLOR_BackgroundColor.md "The Background Color \(BackColor\) property determines the color to use as the background of the object.") |  BackColor |  Yes  
[Bottom Line](Underline.md "If enabled, displays the field with an underline rather than a frame border.") |  BottomLine |  Yes  
[Foreground Color](FORECOLOR_ForegroundColor.md "The Foreground Color \(ForeColor\) property specifies the color to use as the foreground \(usually the text color\).") |  ForeColor |  Yes  
[Frame](FRAME_Frame.md "Determines whether a border is displayed around the widget at run time.") |  Frame |  No  
[Label Font](LABELFONT_LabelFont.md "Font for the label associated with this widget, and the tool tip text.") |  labelfont |  Yes  
[History Size](History.md "Number of lines kept in the widget, expressed as an integer from 1 through 10000.") |  history |  No  
[Output Channel](msgchannel.md "Specifies the information stream to be directed to the output box.") |  msgchannel |  Yes  
[Tool Tip Text](ToolTipText.md "The Tool Tip Text property specifies the text to be displayed when the cursor hovers over the widget.") |  ToolTipText |  Yes  
Vertical Scroll Bar |  VScroll |  Yes  
[Widget Font](FONT_WidgetFont.md "The Widget Font \(Font\) property determines the font used to display the text in this widget.") |  Font |  No  
|  [AttachMargin](AttachMargin.md "Size of the margin, on all sides of the widget, when it is attached to at least one window border.") |  Yes  
|  [PopupRect](PopupRect.md "Defines a rectangle to use as an anchor for a popup form, in character cells or pixels.") |  Yes   
  
## How to

[Setting Widget Properties](settingWidgetProperties.md "Widget properties can be specified in the application .ini file, in the application model, in components \(and their templates\), and in Proc and JavaScript.")