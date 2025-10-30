[📋 Table of Contents](../toc.md)

---

# Attach to Window Border

The Attach to Window Border (Attach) widget property attaches the widget (or area frame) to one or more form window borders or split bars at runtime. This allows the element to be resized or moved when the window is resized or a split bar moved.

"attach={left} {, right} {, top} {,bottom} {,hmove} {,hsize} {,vmove} {,vsize}"

## Usage

Dynamic? |  Yes  
---|---  
Supported in Grid? |  Yes for Grid, No for other widgets  
Dependencies: |  None  
  
## Values

Select the desired combination of options for attaching the widget to the form borders or split bars.

Table 1. Valid Values  Value  |  Description   
---|---  
Left |  Attach to the left window border or nearest vertical split bar to the left of the widget.   
Right |  Attach to the right window border or nearest vertical split bar to the right of the widget. Has precedence over Hsize.   
Top |  Attach to the top window border or nearest horizontal split bar above the widget.   
Bottom |  Attach to the bottom window border or nearest horizontal split bar below the widget. Has precedence over Vsize.   
Hmove |  Link the widget to the right window border or nearest vertical split bar to the right of the widget. The widget remains the same size but moves with the right window border when you resize the window, or it moves with the split bar when you move that.   
Hsize |  Link the widget to the right window border or nearest vertical split bar to the right of the widget. The widget remains the same size until you resize the window, or move the split bar. The right edge of the widget keeps its painted distance from the border while it changes in size horizontally. Has precedence over Hmove.   
Vmove |  Link the widget to the bottom window border or nearest horizontal split bar below the widget. The widget remains the same size but moves with the bottom window border when you resize the window, or moves with the split bar when you move that.   
Vsize |  Link the widget to the bottom window border or nearest horizontal split bar to the bottom of the widget. The widget remains the same size until you resize the window, or move the split bar. Then the bottom edge of the widget keeps its painted distance from the border while it changes in size vertically. Has precedence over Vmove.   
  
## Description

The Attach to Window Border makes it possible to react to changes in the form layout caused by resizing the form window or moving split bars. You can choose to have the widget itself resized or to move it with the window border or split bar.

When specifying the property using $fieldproperties in Proc or in usys.ini, the order of values is not relevant (for example, BOTTOM,RIGHT and RIGHT,BOTTOM are equivalent).

If you attach a widget to a window border or split bar and the user resizes the form at run time, Uniface automatically resizes the widget so that it is aligned with the window border. This also happens when you change the size of the window in Proc using $windowproperties. 

If the window is resized to be larger than its painted size, the widget is attached to the window border. If it is resized to be smaller that its painted size, form scrollbars are displayed and the widget is attached to the form edge.

Depending on the values specified, objects painted between the widget and the selected edge may not be displayed at run time.

By default, there is a margin used when attaching to a border. You can control this margin by setting the AttachMargin property.

By default (from the installed .ini file), a widget is not attached to any edges of a form or form window border or split bar. 

## Attached Entities

When using the Attach property for non-contiguous occurrences (such as an inner entity in an outer entity with multiple occurrences), this can have unexpected effects at runtime. 

For example, assume you have repeating occurrences of ENTITY_A, and ENTITY_A contains an occurrence of ENTITY_B. All the occurrences of ENTITY_B are non-contiguous. If ENTITY_B has the properties, Attach=top and BackColor=blue, each occurrence of Entity_B will be attached to the top of the form.

## Attached Frames

For area frames, you can specify this property on the basis of frame names in the [areaframes] section of the .ini. It is not possible to set this property in the Development Environment. For more information, see [[areaframes]](_areaframes__3845233F7819428F9D5AEBB7A137A884.html "The \[areaframes\] section is used to set properties for area frames in Form and Report components.").

## Using in Proc

For entity-level widgets, you can use $entityproperties or $CurEntProperties to set or get the property and its value. For more information, see [$entityproperties](entityproperties.md "Return or set the current widget properties of an entity.") and [$CurEntProperties](CurEntProperties.md "Sets properties for an inner entity within the current occurrence of its parent entity.").

For field-level widgets, you can use $properties or $fieldproperties to set or get the property and its value. For more information, see [$properties](properties.md "Return or set the current widget properties of a field.") and [$fieldproperties](fieldproperties.md "Return or set the current widget properties of an instance of a field.").

     $properties(FLD1) = "attach=right,bottom"

     vProps = $fieldproperties(FLD1, "attach")

## Applies To

  * Default Entity Widget
  * Grid
  * [Area Frames](areaAndLineFrames.md "Area frames are rectangles that can be used to group, separate, or decorate the contents of a form or report component.")

Field-level widgets:

  * Check Box
  * Color Box
  * Color List
  * Combo Box
  * Command Button
  * Drag-and-Drop
  * Drop-Down List
  * Edit Box
  * Form Container
  * HTML Widget
  * List Box
  * Map
  * Meter
  * Month Calendar
  * OCX Container
  * OLE Container
  * Output Box
  * Picture
  * Radio Group
  * Rich Edit Box
  * Slider
  * Spin Button
  * Tab
  * TabEx
  * Tree

**Related Information**  

[AttachMargin](AttachMargin.md "Size of the margin, on all sides of the widget, when it is attached to at least one window border.")