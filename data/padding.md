[📋 Table of Contents](../toc.md)

---

# Padding

Size of the padding around the label content of a command button or TabEx tab, in pixels.

Attribute  |  Value   
---|---  
Physical Property Name  |  padding  
Property Type  |  String   
Dynamic?  |  Yes   
Default  |  None (equivalent to "padding=")  
Valid Values  |  A comma-separated list that contains four values defining the padding on each side. Each value is a positive integer, optionally followed by px, representing the number of pixels. {TopPadding} ,{RightPadding}, {BottomPadding}, {LeftPadding}  
  
## Description

When setting this property in Proc or the usys.ini file, all four padding values must be specified, even if they are empty. For example, to set the bottom padding to 3 pixels and use the default size for all other padding values, set the property as: "padding=,,3px,".

The larger the padding values are, the less room there is for content.

For the Command Button, this property is only applicable if Representation is Uniface.

If there are any error in the padding string, the Padding property is ignored.

## Setting in Proc

     $fieldproperties(BTN) = "padding=3,2,3,2"

## Applies To

  * [Command Button](Command_button.md "The command button widget is a control that activates the Detail trigger of the associated field, usually when the user clicks the button with the mouse cursor.")
  * TabEx