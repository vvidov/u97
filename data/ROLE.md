[📋 Table of Contents](../toc.md)

---

# Role

The Role widget property determines how the button is activated (by clicking it, pressing Enter, or pressing Escape).

Attribute |  Value  
---|---  
Physical Property Name|  Role  
Property Type|  String   
Dynamic?|  Yes   
Default value|  Normal  
Valid Values|  Normal | Default | Cancel  
Valuev |  Description  
---|---  
Normal|  Button is activated when the user clicks it.   
Default|  Button is activated when the user presses Enter anywhere within the window border. The button is displayed with a thick border.   
Cancel|  Button is activated when the user presses Escape within the window border.   
  
## Description

When the button is activated, the field-level Detail trigger is fired. Use this trigger to define the action associated with the button (default). 

## Applies To

[Command Button](Command_button.md "The command button widget is a control that activates the Detail trigger of the associated field, usually when the user clicks the button with the mouse cursor.")