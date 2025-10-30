[📋 Table of Contents](../toc.md)

---

# Slider

A widget that allows users to enter or modify a value in a field by sliding a knob up or down a groove for which there is a previously defined range of values. 

Characteristic |  Description  
---|---  
Logical Widget Name: |  Slider  
Physical Widget Default Definition:  |  uslider  
Standard Triggers: | 

  * [Detail (Field)](Detail_field_level.md "Location for reacting to ^DETAIL structure editor function, field level.")
  * Value Changed

If the user edits the sliders value, the Value Changed trigger is activated when the mouse button is released. When the user double-clicks the slider widget, the Detail trigger is activated.   
Extended Triggers: |  None  
Supported in Grid? |  No  
  
## Description

The slider widget is a graphical representation of numeric data. The Orientation property defines the exact view of the widget. Unlike the meter widget, the slider widget is editable by the user (unless the widget has the field attribute NED). 

Table 1. Slider Widget Properties Property  |  Physical name  |  Dynamic?   
---|---|---  
[3-D Effect](3D_3DEffect.md "Indicates whether a 3D effect is applied to a frame around the widget at run time.") |  3D |  No   
[Attach to Window Border](ATTACH_AttachToWindowBorder.md "The Attach to Window Border \(Attach\) widget property attaches the widget \(or area frame\) to one or more form window borders or split bars at runtime. This allows the element to be resized or moved when the window is resized or a split bar moved.") |  Attach |  Yes   
[Background Color](BACKCOLOR_BackgroundColor.md "The Background Color \(BackColor\) property determines the color to use as the background of the object.") |  BackColor |  Yes   
[Frame](FRAME_Frame.md "Determines whether a border is displayed around the widget at run time.") |  Frame |  No   
[Label Font](LABELFONT_LabelFont.md "Font for the label associated with this widget, and the tool tip text.") |  LabelFont |  No   
[Major Tick Units](MajorTickUnits.md "Number of major \(annotated\) ticks displayed on the meter or slider widget.") |  MajorTickUnits |  Yes   
[Minor Tick Units](MinorTickUnits.md "Number of minor ticks are displayed between two major ticks.") |  MinorTickUnits |  Yes   
[Maximum Annotation Value](MAXIMUM_MaxAnnotationValue.md "Maximum value of the widget") |  Maximum |  Yes   
[Minimum Annotation Value](MINIMUM_MinAnnotationValue.md "Minimum value allowed for the widget") |  Minimum |  Yes   
[Orientation](Orientation.md "Orientation of the the widgetvertical or horizontal.") |  Orientation |  Yes   
Snap to Ticks |  Snap |  Yes   
|  [AttachMargin](AttachMargin.md "Size of the margin, on all sides of the widget, when it is attached to at least one window border.") |  Yes  
|  [PopupRect](PopupRect.md "Defines a rectangle to use as an anchor for a popup form, in character cells or pixels.") |  Yes