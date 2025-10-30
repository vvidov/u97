[📋 Table of Contents](../toc.md)

---

# Frame Width

Width of the border around the widget in pixels. Default is 1 pixel.

FrameWidth=Number

Example: "FrameWidth=3"

Value  |  Description  
---|---  
Number |  Positive integer indicating the border line width in pixels. Default is 1.  
  
## Usage

Dynamic? |  Yes  
---|---  
Supported in Grid? |  No  
Dependencies: |  For TabEx, Frame must be true.  For command buttons, applicable only if Representation is Uniface.   
  
## Description

To set this property in the Development Environment, click More in the Define Properties dialog.

## Using in Proc

You can use $properties or $fieldproperties to set or get the property and its value. For more information, see [$properties](properties.md "Return or set the current widget properties of a field.") and [$fieldproperties](fieldproperties.md "Return or set the current widget properties of an instance of a field.").

     $fieldproperties(FLD) = "frame=true;framewidth=4"

## Applies To

  * [Command Button](Command_button.md "The command button widget is a control that activates the Detail trigger of the associated field, usually when the user clicks the button with the mouse cursor.")
  * TabEx

**Related Information**  

Frame

Representation