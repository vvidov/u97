[📋 Table of Contents](../toc.md)

---

# GradientStart

The GradientStart property defines the edge of the area frame or entity from which to start shading the gradient background color. The shading ends at the opposite side.

GradientStart= Top | Bottom | Right | Left

Example: "GradientStart=bottom"

## Usage

Dynamic? |  Yes for entities, No for area frames  
---|---  
Supported in Grid? |  No  
Dependencies: |  Applicable only if BackcolorFill is gradient.  
  
## Description

To set this property in the Development Environment, click More in the Define Properties dialog.

## Example: Setting in Proc

For the entities, this property can be set in Proc using the $entityProperties or $curEntProperties Proc commands.

    putitem/id vProperties,"Borderradius","20px"
    putitem/id vProperties,"backcolor","darkseagreen"
    putitem/id vProperties,"backcolorfill","gradient"
    putitem/id vProperties,"gradientstart","bottom"
    
    $entityproperties(ORDER.SALES)=vProperties

Figure 1. Result  
![Entity with graduated color starting at bottom](../images/gradientstart.png)

## Example: Setting in Initialization File

For area frames, you can specify this property on the basis of frame names in the [areaframes] section of the .ini. It is not possible to set this property in the Development Environment. For more information, see [[areaframes]](_areaframes__3845233F7819428F9D5AEBB7A137A884.html "The \[areaframes\] section is used to set properties for area frames in Form and Report components.").

     [areaframes]
    frame_gradient=uframe(backcolor=blue;backcolorfill=gradient;gradientstart=bottom)

## Applies To

  * [Area Frames](areaAndLineFrames.md "Area frames are rectangles that can be used to group, separate, or decorate the contents of a form or report component.")
  * [Default Entity Widget](DefEntityWin.md "In Form components on Windows, when Widget Type = none, the entity uses a multi-occurrence list \(with a minimum of one occurrence\) as the default entity-level widget.")

**Related Information**  

[Gradient Fill Style](BackcolorFill.md "The Gradient Fill Style \(BackColorFill\) property determines whether the background color is solid, or graduated from light to dark.")

[BackColorStart](BackColorStart.md "The BackColorStart widget property determines the color to use at the start of a gradient background in an area frame for entity. The default is white.")

[Background Color](BACKCOLOR_BackgroundColor.md "The Background Color \(BackColor\) property determines the color to use as the background of the object.")