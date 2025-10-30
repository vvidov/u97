[📋 Table of Contents](../toc.md)

---

# Border Width

The BorderWidth widget property defines the line width (in pixels) of the border that is displayed around the widget if the Frame property is selected.

BorderWidth=Number

Example: "BorderWidth=5"

Value  |  Description  
---|---  
Number |  Positive integer indicating the border line width in pixels. Default is 1.  
  
## Usage

Dynamic? |  Yes  
---|---  
Dependencies: |   
  
## Description

Changing the width of the border around the grid widget resizes the viewport (the inside dimensions) of the grid. As a consequence, the Viewport_Resized trigger is fired. 

To set this property in the Development Environment, click More in the Define Properties dialog.

## Applies To

  * Grid

**Related Information**  

Viewport_Resized