[📋 Table of Contents](../toc.md)

---

# Meter

The meter widget displays the value of a field by representing the value as the hand of a gauge for which there is a predefined range of values marked around the outer edge. 

Characteristic |  Description  
---|---  
Logical Widget Name: |  Meter   
Physical Widget Default Definition:  |  umeter  
Standard Triggers: |  [Detail (Field)](Detail_field_level.md "Location for reacting to ^DETAIL structure editor function, field level.") (activated when the user double-clicks the meter widget)   
Extended Triggers: |  None  
Supported in Grid? |  No  
  
## Description

The meter widget is a graphical representation of numeric data. The Sweep Angle and Start Angle properties define the exact view of the widget. The widget is read-only; the user cannot edit its value. 

This widget is not available in character mode. It is mapped to an edit box. 

## Widget Properties

Table 1. Meter Widget Properties Property  |  Physical name  |  Dynamic   
---|---|---  
[3-D Effect](3D_3DEffect.md "Indicates whether a 3D effect is applied to a frame around the widget at run time.") |  3D |  Yes   
[Attach to Window Border](ATTACH_AttachToWindowBorder.md "The Attach to Window Border \(Attach\) widget property attaches the widget \(or area frame\) to one or more form window borders or split bars at runtime. This allows the element to be resized or moved when the window is resized or a split bar moved.") |  Attach |  Yes   
[Background Color](BACKCOLOR_BackgroundColor.md "The Background Color \(BackColor\) property determines the color to use as the background of the object.") |  BackColor |  Yes   
[Foreground Color](FORECOLOR_ForegroundColor.md "The Foreground Color \(ForeColor\) property specifies the color to use as the foreground \(usually the text color\).") |  ForeColor |  Yes   
[Frame](FRAME_Frame.md "Determines whether a border is displayed around the widget at run time.") |  Frame |  Yes   
[Label Font](LABELFONT_LabelFont.md "Font for the label associated with this widget, and the tool tip text.") |  LabelFont |  Yes   
[Major Tick Units](MajorTickUnits.md "Number of major \(annotated\) ticks displayed on the meter or slider widget.") |  MajorTickUnits |  Yes   
Minor Tick Units |  MinorTickUnits |  Yes   
Range and Color |  Range Color |  Yes  
Rim Thickness |  Rim |  Yes   
Starting Angle |  StartAngle |  Yes   
Sweep Angle |  SweepAngle |  Yes   
[Visible Annotation](ANNOTATION_VisibleAnnotation.md "Indicates whether annotation labels are displayed alongside the meter widget at each major tick.") |  Annotation |  Yes   
[Widget Font](FONT_WidgetFont.md "The Widget Font \(Font\) property determines the font used to display the text in this widget.") |  Font |  Yes   
|  PopupRect |  Yes   
 |  |