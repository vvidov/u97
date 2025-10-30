[📋 Table of Contents](../toc.md)

---

# Switch Palette

The Switch Pallette widget property determines whether the image's own color palette is used or whether the current palette, which may be determined elsewhere, is used.

Attribute |  Value | Description  
---|---|---  
Physical Property Name| SwitchPalette|    
Property Type| boolean|    
Dynamic?| Yes|    
Default value| False|    
 | Valid Values|  True | False  
  
## Picture

The Switch Palette property is only applicable if the display hardware is palette-based (most 256-color systems use a palette) and the picture carries a palette with non-standard colors (256-color pictures). 

If True, the display palette is switched to the picture's palette when the picture gets focus. 

Otherwise, the picture is displayed using the current palette. This can be the palette from another application, picture, or a uniform palette (Default). 

## Command Button

For command buttons, this property is supported only when Representation is set to Uniface. 

## Applies To

  * [Picture](Picture_1.md "The picture widget displays an image.")

  * [Command Button](Command_button.md "The command button widget is a control that activates the Detail trigger of the associated field, usually when the user clicks the button with the mouse cursor.")

**Related Information**  

[Representation](REPRESENTATION_1.md "The Representation widget property determines the appearance of the command button when running on the Microsoft Windows operating system.")