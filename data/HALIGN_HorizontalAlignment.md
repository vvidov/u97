[📋 Table of Contents](../toc.md)

---

# Horizontal Alignment

The Horizontal Alignment (Halign) property determines the how the text or image is aligned in the widget, entity, or window. 

Halign=Left | Center | Right

Value  |  Description  
---|---  
(default) |  Data is positioned according to the .ini file. If no entry is specified, the system defaults are used: Center for Pictures and Command buttons or Left for Hyperlinks.   
Left |  Data is left-aligned.  
Center |  Data is positioned in the center of the widget.  
Right |  Data is right-aligned.  
  
## Applies To

  * [Command Button](Command_button.md "The command button widget is a control that activates the Detail trigger of the associated field, usually when the user clicks the button with the mouse cursor.")
  * Hyperlink
  * Picture

  * [Background Image](backimage.md "Image used as background for the application window, form, entity, or area frame.")

## Command Button

For command buttons, this property only works if the Representation property is set to Uniface.

## Example: Setting in Proc

     $fieldproperties(FLD1) = "halign=center;valign=top"

**Related Information**  

Representation