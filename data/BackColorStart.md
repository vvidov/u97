[📋 Table of Contents](../toc.md)

---

#  BackColorStart

The BackColorStart widget property determines the color to use at the start of a gradient background in an area frame for entity. The default is white.

"BackColorStart=ColorName | HexColorNumber"

Example: "BackColorStart=#505050"

Value  |  Description  
---|---  
ColorName |  Name of a web color or system color. For more information, see Standard Colors.  
HexColorNumber |  Hexadecimal number (prefixed by a hash mark) of a color. For example: #D90E1A.  
RGBColor |  RGB (Red Green Blue) numeric values in the form R,G,B. For example 255,0,0  
  
## Usage

Dynamic? |  Yes for entities, No for area frames  
---|---  
Supported in Grid? |  No  
Dependencies: |  Applicable only if BackcolorFill is gradient.  
  
## Description

The BackColorStart enables you to mix two background colors, shading from BackColorStart into BackColor. 

The BackColorStart color starts at the edge specified by If the GradientStart property, if defined. Otherwise, it is applied starting at the top of the widget or frame.

## Example: Setting in Proc

For the entities, this property can be set in Proc using the $entityProperties or $curEntProperties commands.

     variables
      string vProperties
    endvariables
    
    putitem/id vProperties,"Borderradius","20px"
    putitem/id vProperties,"backcolor","darkseagreen"
    putitem/id vProperties,"backcolorfill","gradient"
    putitem/id vProperties,"gradientstart","bottom"
    putitem/id vProperties,"BackColorStart","lightblue"
    
    $entityproperties(ORDER.SALES)=vProperties

Figure 1. Result  
![Entity with graduated color starting at bottom](../images/gradientstartandcolor.png)

## Example: Setting in Initialization File

For area frames, you can specify this property on the basis of frame names in the [areaframes] section of the .ini. It is not possible to set this property in the Development Environment. For more information, see [[areaframes]](_areaframes__3845233F7819428F9D5AEBB7A137A884.html "The \[areaframes\] section is used to set properties for area frames in Form and Report components.").

     [areaframes]
    frame_gradient=uframe(backcolor=red;backcolorfill=gradient;backcolorstart=yellow)

## Applies To

  * [Area Frames](areaAndLineFrames.md "Area frames are rectangles that can be used to group, separate, or decorate the contents of a form or report component.")
  * Default Entity Widget