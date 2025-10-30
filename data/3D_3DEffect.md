[📋 Table of Contents](../toc.md)

---

# 3-D Effect

Indicates whether a 3D effect is applied to a frame around the widget at run time.

3d= True | False

Value  |  Description   
---|---  
True |  A 3-dimensional frame is placed around the widget  
False |  A 1-pixel line is placed around the widget.   
  
## Usage

Dynamic? |  Yes, for Drag and Drop, OLE Container, Picture, and Tree widgets. No, for other widgets  
---|---  
Supported in Grid? |  No  
Dependencies: |  Frame property must be True.  
  
## Description

This property has effect only if the Frame property is selected. The 3D effect is purely visual; no functionality is changed. 

## Check Box

For the check box widget, when True, a 3D effect is applied but only the surrounding frame is in color, not the check box itself. If False, both the check box and the surrounding frame are displayed in color.

## Applies To

  * Check Box
  * Color Box
  * Color List
  * Combo Box
  * Drag-and-Drop
  * Drop-Down List
  * Edit Box
  * Form Container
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
  * Tree

**Related Information**  

Frame