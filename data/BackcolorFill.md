[📋 Table of Contents](../toc.md)

---

# Gradient Fill Style

The Gradient Fill Style (BackColorFill) property determines whether the background color is solid, or graduated from light to dark.

"Backcolorfill=flat | gradient"

Value  |  Description  
---|---  
flat |  Background color is flat. (Default for most widgets)  
gradient |  Background color is graduated. (Default for TabEx widget, Menu, and Panel)  
  
## Usage

Dynamic? |  Yes for widgets, No for aread frames, menus, and panels  
---|---  
Supported in Grid? |  No  
Supported in mobile? |  No  
Dependencies: |  Background Color must be set to a color.  
  
## Entities and Area Frames

When this property is set for an entity or area frame, fields or widgets within its boundaries only inherit the background color, not the gradient.

For entity-level widgets, you can use $entityproperties or $CurEntProperties to set or get the property and its value. For more information, see [$entityproperties](entityproperties.md "Return or set the current widget properties of an entity.") and [$CurEntProperties](CurEntProperties.md "Sets properties for an inner entity within the current occurrence of its parent entity.").

## Menus and Panels

For menus, this property determines the style for the _selected_ menu item. 

For menus and panels, the property must be set using the Menu and Panel settings in the [application] section of usys.ini. For more information, see Menu and Panel.

## Example: Gradient vs Flat Tabs

In the following tabs, the Tab Colors have be set to darkseagrean1, and the Active Tab Background to darkseagreen. 

Figure 1. Gradient Tabs (Backcolorfill=gradient)  
![BackColorFill=gradient](../images/BackColorFill_gradient.png)

Figure 2. Flat Tabs (Backcolorfill=flat)  
![BackColorFill=Flat](../images/BackColorFill_flat.png)

## Using in Proc

For field-level widgets, you can use $properties or $fieldproperties to set or get the property and its value. For more information, see [$properties](properties.md "Return or set the current widget properties of a field.") and [$fieldproperties](fieldproperties.md "Return or set the current widget properties of an instance of a field.").

     $properties(TAB) = "backcolorfill=flat"

## Example: Setting in Initialization File

For area frames, you can specify this property on the basis of frame names in the [areaframes] section of the .ini. It is not possible to set this property in the Development Environment. For more information, see [[areaframes]](_areaframes__3845233F7819428F9D5AEBB7A137A884.html "The \[areaframes\] section is used to set properties for area frames in Form and Report components.").

     [areaframes]
    frame_gradient=uframe(backcolor=red;backcolorfill=gradient;backcolorstart=yellow)

## Applies To

  * [Area Frames](areaAndLineFrames.md "Area frames are rectangles that can be used to group, separate, or decorate the contents of a form or report component.")
  * Default Entity Widget
  * Menu Objects
  * Panels

Field-level widgets:

  * Color List
  * Command Button
  * Drop-Down List
  * List Box
  * TabEx