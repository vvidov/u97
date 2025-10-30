[📋 Table of Contents](../toc.md)

---

# Edit Box

The edit box widget represents a text field and can be used to display and enter data.

Characteristic |  Description  
---|---  
Logical Widget Name: |  EditBox   
Physical Widget Default Definition:  |  ueditbox(font=editfont;autoselect=on;dimmedbackcolor=off)  
Standard Triggers: | 

  * [Detail (Field)](Detail_field_level.md "Location for reacting to ^DETAIL structure editor function, field level.")
  * Value Changed

In Microsoft Windows, also:

  * Field Gets Focus
  * Help (Field)
  * Leave Field
  * Start Modification

Extended Triggers: |  onEdit  
Supported in Grid?: |  Yes  
Supports MSAA?: |  Yes. For more information, see [Accessibility](Accessiblity.md "Causes Uniface applications to return a technical name for supported field widgets. This can be used by testing tools to enable automated testing.").  
  
## Description

The edit box widget supports proportional fonts and can handle all Uniface data types except Image. 

By default, Uniface defines all component fields to which no widget type is attributed as standard Uniface edit boxes, whether they exist in the database or not. Similarly, if the widget for any component field is unavailable at run time, for whatever reason, Uniface treats that field as an edit box. 

Single-line edit boxes print only one line of text (regardless of how they have been painted). Use multiline edit boxes if you need to print all the text in an edit box. 

If you specify Detail for theDouble Click property, you can activate the Detail trigger for an edit box by double-clicking or by using the structure editor function ^DETAIL. 

The edit box widget supports insert mode, but does not support overwrite mode. This is because the Microsoft Windows edit control, which the edit box widget uses, does not support overwrite mode. 

On 32-bit platforms, if you open a new form and the first widget that gets focus is an edit box, the text in the edit box is automatically selected. However, if you clear a form, move focus to an edit box, and perform a retrieve without changing focus, the text in the edit box is not selected because no focus change has taken place. 

In character mode, edit boxes are not supported but are mapped to unifields. 

![Note icon](../images/note_icon.gif)Note:  In Microsoft Windows, hard carriage returns, specified by the user with Enter or Control+Enter, are stored as carriage return/linefeed combinations (two bytes). On some other systems however, only one byte is used. 

## Widget Properties

Table 1. Edit Box Properties Property |  Physical name |  Dynamic  
---|---|---  
[3-D Effect](3D_3DEffect.md "Indicates whether a 3D effect is applied to a frame around the widget at run time.") |  3D |  No  
[Attach to Window Border](ATTACH_AttachToWindowBorder.md "The Attach to Window Border \(Attach\) widget property attaches the widget \(or area frame\) to one or more form window borders or split bars at runtime. This allows the element to be resized or moved when the window is resized or a split bar moved.") |  Attach |  Yes  
[Auto Select](AUTOSELECT_AutoSelect.md "Specify whether the text in the widget is selected when the field gets focus.") |  AutoSelect |  Yes  
Automatic Word Wrap |  WordWrap |  No  
[Background Color](BACKCOLOR_BackgroundColor.md "The Background Color \(BackColor\) property determines the color to use as the background of the object.") |  BackColor |  Yes  
Bottom Line |  BottomLine |  Yes  
[Dimmed Background Color](DimmedBackColor_BackgroundDimming.md "Determines whether the background color of the widget is changed when the field syntax is DIM, so the field cannot get focus or be edited.") |  DimmedBackColor |  Yes  
[Double-Click](DBLCLK_DoubleClick.md "Determines how Uniface reacts when the user double-clicks in this widget.") |  DblClk |  Yes  
[Dynamic](DYNAMIC_Dynamic.md "Determines how the widget is displayed if the field does not have focus.") |  Dynamic |  Yes  
Extended Auto Select |  XAutoSelect |  Yes  
Foreground Color |  ForeColor |  Yes  
Frame |  Frame |  No  
Horizontal Scroll Bar |  Hscroll |  No  
Hover View |  HoverView |  Yes  
Label Font |  LabelFont |  Yes  
[Mouse Pointer](Cursor.md "The Mouse Pointer \(Cursor\) widget property specifies the image to be used on mouse roll-over.") |  Cursor |  Yes  
Multiline |  Multiline |  No  
No Display Character |  NoDisplay |  Yes  
Show Ellipsis |  ShowEllipsis |  No  
StrictSysColor |  StrictSysColor |  Yes  
Tool Tip Text |  ToolTipText |  Yes  
Transparency |  Transparency |  Yes  
Vertical Scroll Bar |  Vscroll |  No  
Widget Font |  Font |  Yes  
|  [AttachMargin](AttachMargin.md "Size of the margin, on all sides of the widget, when it is attached to at least one window border.") |  Yes  
|  Inherit Colors |  Yes  
|  [EditDelay](editDelay.md "Determines whether the onEdit extended trigger is fired after a delay of 200 milliseconds, or after every change the user makes to the value of the edit box. By default, it is True which applies a delay.") |  Yes   
|  OnEdit |  Yes   
|  PopupRect |  Yes   

**Related Information**  

Unifields