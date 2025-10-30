[📋 Table of Contents](../toc.md)

---

# AttachMargin

Size of the margin, on all sides of the widget, when it is attached to at least one window border.

Attribute  |  Value   
---|---  
Physical Property Name  |  AttachMargin  
Property Type  |  String  
Dynamic?  |  Yes   
Default  |  classic (= 5 pixels)  
Valid Values  |  Numberpx   
  
## Description

The AttachMargin property can be set in the usys.ini file, in Proc, or using the More button in the Define Widget Properties dialog. 

This property is especially useful for the form container widget, where you may not want a visible border around nested forms. In this case, you can specify "attachmargin=0px".

If not defined, the value is classic.

## Example: Setting in Proc

     $properties(FLD) = "attach="top right;attachmargin=0px"

## Applies To

  * Default Entity Widget

  * Color Box
  * Color List
  * Combo Box
  * Command Button
  * Drag-and-Drop
  * Drop-Down List
  * Edit Box
  * Form Container
  * Grid
  * HTML Widget
  * List Box
  * Map
  * Meter
  * Month Calendar
  * OCX Container
  * OLE Container
  * Output Box
  * Picture
  * Radio Group
  * Rich Edit Box
  * Slider
  * Spin Button
  * Tab
  * TabEx
  * Tree

**Related Information**  

Attach to Window Border