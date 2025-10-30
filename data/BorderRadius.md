[📋 Table of Contents](../toc.md)

---

# BorderRadius

The BorderRadius property causes the border of the area frame or entity to have rounded corners. The degree of rounding is determined by the value of the property.

"BorderRadius=Numberpx"

Example: "BorderRadius=20px"

Value  |  Description  
---|---  
0 |  Border has square corners  
Xpx |  Value from 0px through 100px which defines the radius of the curve that makes the corner round. The smaller the value, the less round the corner.  
  
## Usage

Dynamic? |  Yes for entities, No for area frames  
---|---  
Supported in Grid? |  No  
Dependencies: |  BorderRadius is applicable only if BorderType is flat.  
  
## Description

![Note icon](../images/note_icon.gif)Note: 

When applying rounded corners, be aware that widgets, labels, and images within the area frame or entity that are positioned at the edge of the frame will override the corner rounding. 

![Falt border with 30px border radius cuto off by field at edge of entity frame.](../images/BorderRadius30.png)

## Example: Setting in Proc

For the entity widget, this property can be set in Proc using the $entityProperties or $curEntProperties Proc commands.

    putitem/id vProperties,"BorderType","flat"
    putitem/id vProperties,"BorderColor","purple"
    putitem/id vProperties,"BorderRadius","20px"
    
    $entityproperties(ORDER.SALES)=vProperties

Figure 1. Result  
![Flat entity border with with rounded corners](../images/flatEntityFrameRounded.png)

## Example: Setting in Initialization File

For area frames, it is only possible to set this property in the initialization file.

     [areaframes]
    frame_round=uframe(bordertype=flat;borderradius=15px)

## Applies To

  * [Area Frames](areaAndLineFrames.md "Area frames are rectangles that can be used to group, separate, or decorate the contents of a form or report component.")
  * Default Entity Widget