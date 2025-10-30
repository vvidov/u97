[📋 Table of Contents](../toc.md)

---

# Frame Type

Controls the appearance of the frame around the widget. 

FrameType= 3D | Flat | Top | Bottom | Off

Example: "frametype=flat"

![Uniface buttons showing different frame types](../images/frametypeButtons.png)

Value  |  Description  
---|---  
3D |  Button is displayed with a 3D frame  
Flat |  Button is displayed with a flat frame, consistent with Windows 8 and higher.  
Top |  The button frame consist of a single line at the top of the button  
Bottom |  The button frame consist of a single line at the bottom of the button  
Off |  No frame is displayed around the button  
  
## Usage

Dynamic? |  Yes  
---|---  
Supported in Grid? |  No  
Dependencies: |  Representation property must be set to Uniface  
  
## Description

To set this property in the Development Environment, click More in the Define Properties dialog.

## Example: Setting in Proc

You can use $properties or $fieldproperties to set or get the property and its value. For more information, see [$properties](properties.md "Return or set the current widget properties of a field.") and [$fieldproperties](fieldproperties.md "Return or set the current widget properties of an instance of a field.").

     ;trigger Execute
    variables
      string vProps
    endvariables
    
    putitem/id vProps, "representation","uniface"
    putitem/id vProps, "frametype","flat"
    putitem/id vProps, "transparency","true"
    putitem/id vProps, "framecolor","purple"
    
    $properties(BTN) = vProps
    edit

## Applies To

  * [Command Button](Command_button.md "The command button widget is a control that activates the Detail trigger of the associated field, usually when the user clicks the button with the mouse cursor.")