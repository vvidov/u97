[📋 Table of Contents](../toc.md)

---

# Radio Group

The radio group widget is displayed as a set of mutually exclusive choices, each of which is displayed as a radio button. 

Characteristic |  Description  
---|---  
Logical Widget Name: |  RadioGroup   
Physical Widget Default Definition:  |  uradiogroup(font=label)  
Standard Triggers: | 

  * [Detail (Field)](Detail_field_level.md "Location for reacting to ^DETAIL structure editor function, field level.")
  * Value Changedactivated each time you select a new value for the field. Code any associated action in the Value Changed trigger for a radio group. 

Extended Triggers: |  None  
Supported in Grid? |  No  
  
## Description

A radio group is a field that is displayed as a group of two or more mutually exclusive options. An option can be selected by an associated radio button. Selecting one option disables all other options. 

You can attribute any value you like to the options in a radio group. In the Value and Representation properties, you can define the real (database or otherwise) value for each option, and the representation text displayed on the screen. The maximum number of buttons in a radio group widget depends on the ValRep for that widget.

## Character Mode

In character mode, the selected option of a radio group displays the VIEW_RADIO character. All other options display the VIEW_RADIO_OFF character. If the widget does not have enough room to display all of its options, the widget displays either the VIEW_MOREUP or VIEW_MOREDOWN character. These are displayed with the inverse of the video attributes of the widget. The video attributes of the widget are set by the $RADIO_BUTTON assignment file setting. 

## Widget Properties

Table 1. Radio Group Widget Properties Property |  Physical name |  Dynamic  
---|---|---  
[3-D Effect](3D_3DEffect.md "Indicates whether a 3D effect is applied to a frame around the widget at run time.") |  3D |  No  
[Alignment](align_Alignment.md "Specify the alignment of the radio group options.") |  Align |  No  
[Attach to Window Border](ATTACH_AttachToWindowBorder.md "The Attach to Window Border \(Attach\) widget property attaches the widget \(or area frame\) to one or more form window borders or split bars at runtime. This allows the element to be resized or moved when the window is resized or a split bar moved.") |  Attach |  Yes  
[AttachMargin](AttachMargin.md "Size of the margin, on all sides of the widget, when it is attached to at least one window border.") |  AttachMargin |  Yes  
[Background Color](BACKCOLOR_BackgroundColor.md "The Background Color \(BackColor\) property determines the color to use as the background of the object.") |  BackColor |  Yes  
[Foreground Color](FORECOLOR_ForegroundColor.md "The Foreground Color \(ForeColor\) property specifies the color to use as the foreground \(usually the text color\).") |  ForeColor |  Yes  
[Frame](FRAME_Frame.md "Determines whether a border is displayed around the widget at run time.") |  Frame |  Yes  
[Label Font](LABELFONT_LabelFont.md "Font for the label associated with this widget, and the tool tip text.") |  LabelFont |  Yes  
[Number of Columns](Columns_NumberOfColumns.md "Number of columns used to display the options in the radio group.") |  Columns |  Yes  
Number of Rows |  Rows |  Yes  
Value and Representation |  |  Yes  
[Widget Font](FONT_WidgetFont.md "The Widget Font \(Font\) property determines the font used to display the text in this widget.") |  Font |  Yes  
Transparency |  Transparency |  Yes  
[PopupRect](PopupRect.md "Defines a rectangle to use as an anchor for a popup form, in character cells or pixels.") |  PopupRect |  Yes   
[Inherit Colors](InheritColors.md "Determines whether the background and foreground colors of the parent entity or form are inherited from a parent object.") |  InheritColors |  Yes   

**Related Information**  

UIState