[📋 Table of Contents](../toc.md)

---

# Vertical Scaling

The Vertical Scaling (Vscale) property determines how an image is vertically scaled; valid only for Image data types.

Vscale=Percentage | Auto

Value  |  Description  
---|---  
(Default) |  100; no scaling is applied  
Percentage |  Positive integer from 1 through 10000.  
Auto |  Scale the image to fit the width of the widget. Instead of preserving the aspect ratio, it stretches the image to fit the widget.   
  
## Usage

Dynamic? |  Yes  
---|---  
Supported in Grid? |  No  
Dependencies: |  Depends on widget  
  
## Description

Vertical Scale is valid only for the Image data type.

If the Preserve Aspect property is True, the larger of Horizontal Scale and Vertical Scale properties are ignored. 

## Command Button

For command buttons, this property only works if the Representation property is set to Uniface.

## Applies To

  * [Command Button](Command_button.md "The command button widget is a control that activates the Detail trigger of the associated field, usually when the user clicks the button with the mouse cursor.")
  * [Picture](Picture_1.md "The picture widget displays an image.")

  * [Background Image](backimage.md "Image used as background for the application window, form, entity, or area frame.")

**Related Information**  

[Horizontal Scaling](HSCALE_HorizontalScaling.md "The Horizontal Scaling \(Hscale\) property determines how the image is horizontally scaled; valid only for Image data types.")

[Representation](REPRESENTATION_1.md "The Representation widget property determines the appearance of the command button when running on the Microsoft Windows operating system.")

[Preserve Aspect Ratio](PRESERVEASPECT_PreserveAspectRatio.md "The Preserve Aspect Ratio \(PreserveAspect\) whether the aspect ratio of the image is preserved at all times")