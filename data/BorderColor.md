[📋 Table of Contents](../toc.md)

---

# BorderColor

The BorderColor property displays a border of the specified color around the area frame or entity. It is applicable only if the BorderType property is flat.

"BorderColor=ColorName | HexColorNumber"

Example: "BorderColor=#505050"

Value  |  Description  
---|---  
ColorName |  Name of a web color or system color. For more information, see Standard Colors.  
HexColorNumber |  Hexadecimal number (prefixed by a hash mark) of a color. For example: #D90E1A.  
RGBColor |  RGB (Red Green Blue) numeric values in the form R,G,B. For example 255,0,0  
  
## Usage

Dynamic? |  Yes for entities, No for area frames  
---|---  
Supported in Grid? |  No  
Dependencies: |  BorderColor is applicable only if BorderType is flat.  
  
## Description

To set this property in the Development Environment, click More in the Define Properties dialog.

## Example: Setting in Proc

For the entity widget, this property can be set in Proc using the $entityProperties or $curEntProperties Proc commands.

    putitem/id vProperties,"BorderType","flat"
    putitem/id vProperties,"BorderColor","purple"
    putitem/id vProperties,"BorderRadius","20px"
    
    $entityproperties(ORDER.SALES)=vProperties

Figure 1. Result  
![Flat entity border with with rounded corners](../images/flatEntityFrameRounded.png)

## Example: Setting in Initialization File

For area frames, you can specify this property on the basis of frame names in the [areaframes] section of the .ini. It is not possible to set this property in the Development Environment. For more information, see [[areaframes]](_areaframes__3845233F7819428F9D5AEBB7A137A884.html "The \[areaframes\] section is used to set properties for area frames in Form and Report components.").

     [areaframes]
    frame_basic=uframe(bordertype=flat;bordercolor=red)

## Applies To

  * [Area Frames](areaAndLineFrames.md "Area frames are rectangles that can be used to group, separate, or decorate the contents of a form or report component.")
  * Default Entity Widget