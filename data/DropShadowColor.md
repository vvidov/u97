[📋 Table of Contents](../toc.md)

---

# DropShadowColor

The DropShadowColor property causes the area frame or entity to be displayed with a 4-pixel shadow of the specified color to the right and bottom of the object. 

"DropShadowColor=ColorName | HexColorNumber"

Example: "DropShadowColor=blue"

Value  |  Description  
---|---  
ColorName |  Name of a web color or system color. For more information, see Standard Colors.  
HexColorNumber |  Hexadecimal number (prefixed by a hash mark) of a color. For example: #D90E1A.  
RGBColor |  RGB (Red Green Blue) numeric values in the form R,G,B. For example 255,0,0  
  
## Usage

Dynamic? |  Yes for entities, No for area frames  
---|---  
Supported in Grid? |  No  
Dependencies: |  Yes. A background color must be defined for the area frame or entity. For more information, see [Background Color](BACKCOLOR_BackgroundColor.md "The Background Color \(BackColor\) property determines the color to use as the background of the object.").  
  
## Description

The shadow that is displayed when this property is set is 4 pixels wide. When defining a layout in the Development Environment, a 5-pixel space is reserved to the right and bottom of the area frame or entity. It is not possible to position a field or other object in this space to ensure that the shadow does not obscure an object beneath it at runtime.

To set this property in the Development Environment, click More in the Define Properties dialog.

## Example: Setting in Proc

For the entity widget, this property can be set in Proc using the $entityProperties or $curEntProperties Proc commands.

     variables
      string vProperties
    endvariables
    
    putitem/id vProperties,"backcolor","lightblue")
    putitem/id vProperties,"dropShadowColor","dimgray")
    $entityproperties(ORDER.SALES)=vProperties

Figure 1. Result  
![Entity with blue background and dark blue drop shadow.](../images/DropShadowColor.png)

## Example: Setting in Initialization File

For area frames, you can specify this property on the basis of frame names in the [areaframes] section of the .ini. It is not possible to set this property in the Development Environment. For more information, see [[areaframes]](_areaframes__3845233F7819428F9D5AEBB7A137A884.html "The \[areaframes\] section is used to set properties for area frames in Form and Report components.").

     [areaframes]
    frame_greendrop=uframe(backcolor=darkseagreen,dropShadowCOlor=darkseagreen4)

## Applies To

  * [Area Frames](areaAndLineFrames.md "Area frames are rectangles that can be used to group, separate, or decorate the contents of a form or report component.")
  * [Default Entity Widget](DefEntityWin.md "In Form components on Windows, when Widget Type = none, the entity uses a multi-occurrence list \(with a minimum of one occurrence\) as the default entity-level widget.")