[📋 Table of Contents](../toc.md)

---

# Horizontal Scaling

The Horizontal Scaling (Hscale) property determines how the image is horizontally scaled; valid only for Image data types. 

Hscale=Percentage | Auto

Value  |  Description  
---|---  
(Default) |  100; no scaling is applied.   
Percentage |  Positive or negative integer from 1 through 10000. Negative values enable you to mirror images. 100; no scaling is applied.   
Auto |  Scale the image horizontally to fit the widget. Instead of preserving the aspect ratio, it stretches the image to fit the widget.   
  
## Usage

Dynamic? |  Yes  
---|---  
Supported in Grid? |  No  
Dependencies: |  Depends on widget  
  
## Description

If the Preserve Aspect property is True, the larger of Horizontal Scaling and Vertical Scale properties is ignored. 

## Command Button

For command buttons, this property only takes effect if the Representation property is set to Uniface.

## Example: Setting in Proc

Set the scale to 80 percent:

     $fieldproperties(FLD1) = "hscale=80"

## Applies To

  * [Command Button](Command_button.md "The command button widget is a control that activates the Detail trigger of the associated field, usually when the user clicks the button with the mouse cursor.")
  * Picture

  * [Background Image](backimage.md "Image used as background for the application window, form, entity, or area frame.")

**Related Information**  

Vertical Scaling