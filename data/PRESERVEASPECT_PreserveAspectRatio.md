[📋 Table of Contents](../toc.md)

---

# Preserve Aspect Ratio

The Preserve Aspect Ratio (PreserveAspect) whether the aspect ratio of the image is preserved at all times

PreserveAspect="True | False"

Value  |  Description  
---|---  
True |  The aspect ratio is always preserved   
False |  The image will be scaled to fit the widget, entity, or window.   
  
## Command Buttons

For command buttons, this property only takes effect if the Representation property is set to Uniface.

## Picture Widgets

If the picture widget is used for printing, you can also set the AllowVerticalExpansion property, which allows the widget to be expanded while still preserving the image's aspect ratio.

## Applies To

  * [Command Button](Command_button.md "The command button widget is a control that activates the Detail trigger of the associated field, usually when the user clicks the button with the mouse cursor.")
  * [Map](Map.md "The map widget defines areas of an image field that are potentially sensitive to mouse action.")
  * [Picture](Picture_1.md "The picture widget displays an image.")

  * [Background Image](backimage.md "Image used as background for the application window, form, entity, or area frame.")

**Related Information**  

[AllowVerticalExpansion](Allow_Vertical_Expansion.md "Allows the a picture widget to be vertically expanded when it is printed")

Representation