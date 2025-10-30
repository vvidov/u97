[📋 Table of Contents](../toc.md)

---

# Frame Color

The FrameColor widget property determines the color of the frame around the widget, if a frame is specified.

FrameColor=ColorName | HexColor

Example: "framecolor=red"

Value  |  Description  
---|---  
ColorName |  Name of a web color or system color. For more information, see Standard Colors.  
HexColorNumber |  Hexadecimal number (prefixed by a hash mark) of a color. For example: #D90E1A.  
RGBColor |  RGB (Red Green Blue) numeric values in the form R,G,B. For example 255,0,0  
  
## Usage

Dynamic? |  Yes  
---|---  
Supported in Grid? |  No  
Dependencies: |  For Drop-Down List and TabEx, Frame must be true. For command buttons, Representation must be Uniface.  
  
## Drop-Down List and TabEx

By default, if Frame is true, a frame is displayed according to the Windows default or theme. If a valid color is defined for the FrameColor, the specified color is used instead of the default.

## Command Button

For command buttons, this property is supported only when the Representation property is set to Uniface. The default frame color is black, but you can use the FrameColor property to set it to another color.

However, if FrameType is set to 3D, the FrameColor is applied only when the command button has focus. 

To set this property in the Development Environment, click More in the Define Properties dialog.

## Applies To

  * [Command Button](Command_button.md "The command button widget is a control that activates the Detail trigger of the associated field, usually when the user clicks the button with the mouse cursor.")
  * [Drop-Down List](Drop_down_list.md "The drop-down list widget allows the user to select one value from a list of alternative choices.")
  * TabEx

**Related Information**  

Frame

Frame Type