[📋 Table of Contents](../toc.md)

---

# Vertical Alignment

The Vertical Alignment (Valign) widget property determines the vertical alignment of any data (text or image) in the widget. 

valign="Top | Center | Bottom"

Value  |  Description  
---|---  
(default)  |  Data is positioned according to the .ini file. If no entry is specified, the system defaults are used: Center for Pictures and Command buttons.  
Top |  Data is positioned at the top of the widget. Default for Hyperlink widget.  
Center |  Data is positioned in the center of the widget. Default for Picture and CommandButton widgets  
Bottom |  Data is positioned at the bottom of the widget.   
  
## Usage

Dynamic? |  Yes  
---|---  
Supported in Grid? |  Yes   
Dependencies: |  Depends on widget  
  
## Description

For command buttons, this property only works if the Representation property is set to Uniface.

For grid widgets, this property applies to cells in the grid.

## Applies To

  * [Command Button](Command_button.md "The command button widget is a control that activates the Detail trigger of the associated field, usually when the user clicks the button with the mouse cursor.")
  * [Grid](Grid.md "An entity-level widget that represents the fields and occurrences of the entity within a grid framework, resembling a spreadsheet.")
  * [Hyperlink](Hyperlink_1.md "The hyperlink widget activates the Detail trigger for the corresponding field.")
  * [Picture](Picture_1.md "The picture widget displays an image.")

  * [Background Image](backimage.md "Image used as background for the application window, form, entity, or area frame.")

**Related Information**  

[Representation](REPRESENTATION_1.md "The Representation widget property determines the appearance of the command button when running on the Microsoft Windows operating system.")