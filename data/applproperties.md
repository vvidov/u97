[📋 Table of Contents](../toc.md)

---

# $applproperties

Set the representation properties of the startup shell.

$applproperties() = Properties

## Arguments

  * Propertiesassociative list of properties and their values

Table 1. Properties set by $applproperties Property |  Physical Property Name |  Description  
---|---|---  
Background Color |  BackColor |  Background color of the window.  
Background Image |  BackImage |  Background image of the window.   
Horizontal Alignment |  HAlign |  Horizontal alignment of the background image  
Horizontal Scaling |  HScale |  Horizontal scaling of the background image  
Vertical Alignment |  VAlign |  Vertical alignment of background image  
Vertical Scaling |  VScale |  Vertical scaling of background image  
Preserve Aspect Ratio |  PreserveAspect  |  Specify whether to preserve the aspect ratio of the background image at all times.  
MessageLine |  MessageLine  |  Show or hide the message line at the bottom of the application window  
  
## Return Values

Table 2. Values of $procerror Commonly Returned Following $applproperties Value |  Error constant  |  Meaning   
---|---|---  
-1110  |  UPROCERR_TOPIC  |  Topic name not known. Invalid property specified.  
  
## Use

Allowed in startup shells. 

## Description

Setting properties using $applproperties overrides the values set in the initialization file with the Shell definition, or values set in the startup shell definition in the Development Environment. For more information, see Shell.

## Example: Using $applproperties

     $applproperties() = "backimage=^LOGO"

     $applproperties() = "backimage=@logo.jpg;"

**Related Information**  

[$applname](applname.md "Return the name of the startup shell.")

$appltitle