[📋 Table of Contents](../toc.md)

---

# Define Edit Box Properties

Define the properties for this edit box widget.

For information on edit box widgets, see [Edit Box](Edit_box.md "The edit box widget represents a text field and can be used to display and enter data.").

## Properties

Table 1. Edit Box Properties Property |  Physical name |  Dynamic  
---|---|---  
[3-D Effect](3D_3DEffect.md "Indicates whether a 3D effect is applied to a frame around the widget at run time.") |  3D |  No  
[Attach to Window Border](ATTACH_AttachToWindowBorder.md "The Attach to Window Border \(Attach\) widget property attaches the widget \(or area frame\) to one or more form window borders or split bars at runtime. This allows the element to be resized or moved when the window is resized or a split bar moved.") |  Attach |  Yes  
[Auto Select](AUTOSELECT_AutoSelect.md "Specify whether the text in the widget is selected when the field gets focus.") |  AutoSelect |  Yes  
Automatic Word Wrap |  WordWrap |  No  
[Background Color](BACKCOLOR_BackgroundColor.md "The Background Color \(BackColor\) property determines the color to use as the background of the object.") |  BackColor |  Yes  
[Bottom Line](Underline.md "If enabled, displays the field with an underline rather than a frame border.") |  BottomLine |  Yes  
[Dimmed Background Color](DimmedBackColor_BackgroundDimming.md "Determines whether the background color of the widget is changed when the field syntax is DIM, so the field cannot get focus or be edited.") |  DimmedBackColor |  Yes  
[Double-Click](DBLCLK_DoubleClick.md "Determines how Uniface reacts when the user double-clicks in this widget.") |  DblClk |  Yes  
[Dynamic](DYNAMIC_Dynamic.md "Determines how the widget is displayed if the field does not have focus.") |  Dynamic |  Yes  
Extended Auto Select |  XAutoSelect |  Yes  
[Foreground Color](FORECOLOR_ForegroundColor.md "The Foreground Color \(ForeColor\) property specifies the color to use as the foreground \(usually the text color\).") |  ForeColor |  Yes  
[Frame](FRAME_Frame.md "Determines whether a border is displayed around the widget at run time.") |  Frame |  No  
[Horizontal Scroll Bar](HSCROLL_HorizontalScrollBar.md "Determines whether a horizontal scroll bar is displayed for this widget.") |  Hscroll |  No  
[Hover View](HoverView.md "Display the contents of a field in a tool tip when the cursor is positioned over the field.") |  HoverView |  Yes  
[Label Font](LABELFONT_LabelFont.md "Font for the label associated with this widget, and the tool tip text.") |  LabelFont |  Yes  
[Mouse Pointer](Cursor.md "The Mouse Pointer \(Cursor\) widget property specifies the image to be used on mouse roll-over.") |  Cursor |  Yes  
[Multiline](MULTILINE_Multiline.md "Determines whether the data in the widget is displayed on more than one line, and whether carriage returns can be used when entering data.") |  Multiline |  No  
[No Display Character](NODISPLAY_NoDisplayCharacter.md "Specifies the character to be echoed to the screen if the entered text should not be echoed.") |  NoDisplay |  Yes  
[Show Ellipsis](ShowEllipsis.md "If enabled, displays an ellipsis \(\) if there is more data than fits in a text field.") |  ShowEllipsis |  No  
[StrictSysColor](StrictSysColor.md "Determines whether the backgournd color is determined by the Background color property or the form color.") |  StrictSysColor |  Yes  
[Tool Tip Text](ToolTipText.md "The Tool Tip Text property specifies the text to be displayed when the cursor hovers over the widget.") |  ToolTipText |  Yes  
[Transparency](Transparency.md "Determines whether the widget is transparent so that the underlying color or image of the form or entity is visible.") |  Transparency |  Yes  
Vertical Scroll Bar |  Vscroll |  No  
[Widget Font](FONT_WidgetFont.md "The Widget Font \(Font\) property determines the font used to display the text in this widget.") |  Font |  Yes  
|  [AttachMargin](AttachMargin.md "Size of the margin, on all sides of the widget, when it is attached to at least one window border.") |  Yes  
|  [Inherit Colors](InheritColors.md "Determines whether the background and foreground colors of the parent entity or form are inherited from a parent object.") |  Yes  
|  [EditDelay](editDelay.md "Determines whether the onEdit extended trigger is fired after a delay of 200 milliseconds, or after every change the user makes to the value of the edit box. By default, it is True which applies a delay.") |  Yes   
|  [OnEdit](enableOnEdit.md "Determines whether the OnEdit extended trigger is fired for this widget. By default, it is False.") |  Yes   
|  [PopupRect](PopupRect.md "Defines a rectangle to use as an anchor for a popup form, in character cells or pixels.") |  Yes   
  
## How to

[Setting Widget Properties](settingWidgetProperties.md "Widget properties can be specified in the application .ini file, in the application model, in components \(and their templates\), and in Proc and JavaScript.")