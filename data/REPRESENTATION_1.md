[📋 Table of Contents](../toc.md)

---

# Representation

The Representation widget property determines the appearance of the command button when running on the Microsoft Windows operating system. 

Attribute |  Value  
---|---  
Physical Property Name |  Representation  
Property Type|  String  
Dynamic?|  Yes. Only if the command button has not yet been displayed.  
Default Value|  Operating system default  
Valid Values|  Windows | Uniface | Header  
Value |  Description  
---|---  
Windows|  Use the Windows command button.   
Uniface|  Use the Uniface command button, which provides more control over the appearance of the button.  
Header|  Use the Windows button used in Windows ListView headers   
  
## Description

If the Representation property is set to Uniface, you have much greater control over the appearance of the button. For example, you can:

  * Control the alignment of the button text and image

  * Set background and foreground colors for the button, and change the color of the button text depending on the state.

  * Display an image in the button, either with or without text.

  * Completely replace the representation of the button with an image, and use different images depending on the button state

  * Give the button a flat appearance, commonly seen in Windows 8 (and higher) and mobile applications.

## Applies To

[Command Button](Command_button.md "The command button widget is a control that activates the Detail trigger of the associated field, usually when the user clicks the button with the mouse cursor.")