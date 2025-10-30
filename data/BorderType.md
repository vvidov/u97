[📋 Table of Contents](../toc.md)

---

# BorderType

The BorderType property is used to display a flat or grooved border around an area frame, grid, or the default entity widget.

"BorderType= | off | groove | flat"

Example: "BorderType=groove"

Value  |  Description |  Image  
---|---|---  
off |  Do not show a border |   
groove |  Display a grooved border with a width of 2 pixels around the area frame or entity.  |  ![3 D entity border](../images/BorderTypeGroove.png)  
flat |  Display a 1-pixel border around area frame or entity. By default the color of the border is dark gray, but this can be changed using the BorderColor property. |  ![Flat entity border](../images/BorderTypeFlat.png)  
  
## Usage

Dynamic? |  Yes for entities, No for area frames  
---|---  
Dependencies: |  The BorderColor and BorderRadius properties are applicable only if BorderType is flat.  
  
## Description

Use the BorderType property to define a flat border that can be styled, or a grooved border. In both cases, the border is separate from the border defined by the Border property (set from the context menu in the component layout).

In contrast to the Border property, when the BorderType property is set to flat or groove:

  * There is no gap between the inside area and the border. If a background color is applied to the object, it completely fills the object. 

  * If the Attach property is true, the border is resized when the entity or frame is resized.

  * The BorderType property can be set in the initialization file. 

  * For the default entity widget and grid widget, BorderType can also be set declaratively in the widget properties, and dynamically in Proc using $entityproperties. 

To set this property in the Development Environment, click More in the Define Properties dialog.

## Compatibility

Compatibility issues can arise when setting this property for area or entity frames for which the Border and or Color properties are already set.

  * If both the Border and BorderType properties are set, two borders are displayed. 

  * If the Color is set for an area frame or entity, _all_ properties set in the initialization file are ignored, including BorderType and colors. 

## Example: Setting in Proc

For the entity and grid widgets, this property can be set in Proc using the $entityProperties or $curEntProperties Proc commands.

     putitem/id vProperties,"BorderType","flat"
    putitem/id vProperties,"BorderColor","red"
    $entityproperties(ENTITY.MODEL)=vProperties

## Example: Setting in Initialization File

For area frames, you can specify this property on the basis of frame names in the [areaframes] section of the .ini. It is not possible to set this property in the Development Environment. For more information, see [[areaframes]](_areaframes__3845233F7819428F9D5AEBB7A137A884.html "The \[areaframes\] section is used to set properties for area frames in Form and Report components.").

     [areaframes]
    frame_basic=uframe(bordertype=flat;bordercolor=red)
    
    [entities]
    MyEnt.MyModel.MyComponent=udefentity(bordertype=flat;bordercolor=green)

## Applies To

  * [Area Frames](areaAndLineFrames.md "Area frames are rectangles that can be used to group, separate, or decorate the contents of a form or report component.")
  * Default Entity Widget
  * Grid

**Related Information**  

Border