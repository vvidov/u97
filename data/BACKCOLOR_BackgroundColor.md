[📋 Table of Contents](../toc.md)

---

# Background Color

The Background Color (BackColor) property determines the color to use as the background of the object.

"BackColor=ColorName | HexColorNumber"

Value  |  Description  
---|---  
ColorName |  Name of a web color or system color. For more information, see Standard Colors.  
HexColorNumber |  Hexadecimal number (prefixed by a hash mark) of a color. For example: #D90E1A.  
RGBColor |  RGB (Red Green Blue) numeric values in the form R,G,B. For example 255,0,0  
  
## Usage

Dynamic? |  Yes for widgets, No for other objects  
---|---  
Supported in Grid? |  Depends on widget  
Dependencies: |  Depends on widget. See Dependencies and Limitations  
  
## Description

Uniface follows Windows behavior in applying colors. Depending on the Windows version and the object, the color may not always be applied. For example, the color determined by the theme may take precedence over the foreground and background color values of widgets.

When set dynamically, all widgets accept the property, but some will ignore it. For example, the command button color cannot be changed. 

For menus, panels, and area frames, this is a static property that can only be set in the initialization file (usys.ini). For more information, see Menu and [[areaframes]](_areaframes__3845233F7819428F9D5AEBB7A137A884.html "The \[areaframes\] section is used to set properties for area frames in Form and Report components.").

For forms and startup shells, this property is a static property that can only be set in Proc before the shell or component is displayed. For forms, use $windowproperties. For startup shells, use  $applproperties. For more information, see [$windowproperties](windowproperties.md "Set or return the current window properties of a form instance.") and [$applproperties](applproperties.md "Set the representation properties of the startup shell.").

For entity-level widgets, you can use $entityproperties or $CurEntProperties to set or get the property and its value. For more information, see [$entityproperties](entityproperties.md "Return or set the current widget properties of an entity.") and [$CurEntProperties](CurEntProperties.md "Sets properties for an inner entity within the current occurrence of its parent entity.").

For field-level widgets, you can use $properties or $fieldproperties to set or get the property and its value. For more information, see [$properties](properties.md "Return or set the current widget properties of a field.") and [$fieldproperties](fieldproperties.md "Return or set the current widget properties of an instance of a field.").

## Dependencies and Limitations

In some circumstances, this property is not supported:

  * Formsproperty has no effect if a background image is defined for the form.

  * Command Buttonsupported only when Representation is set to Uniface. 

  * Check Boxonly supported for the label color, not the checkbox itself.

  * Hyperlinksupported only when Transparency is switched off 

  * OCX Containeralways overlapped by OCX control 

  * Radio Groupsupported only for the labels and the label area. 

Avoid combining Uniface index colors with the Foreground and Background properties. 

For example, if you have set the Foreground and Background colors, you should not use curoccvideo or fieldvideo because these statements set an index color. When the item loses focus, the color is restored to the default index color, not to the Foreground and Background colors. 

## Example: Setting Widget Colors in Proc

The following code example builds a list of properties (vProperties) and assigns them to the widget of field FLD1:

     putitem/id vProperties,"backcolor","lightskyblue"
    putitem/id vProperties,"forecolor","#000000"
    $fieldproperties(FLD1)=vProperties

The widget now has a light blue background and black foreground (text).

## Applies To

  * Forms
  * Startup Shells
  * Menu Objects
  * Panels
  * [Area Frames](areaAndLineFrames.md "Area frames are rectangles that can be used to group, separate, or decorate the contents of a form or report component.")
  * Default Entity Widget

Field-level widgets:

  * Check Box
  * Color Box
  * Color List
  * Combo Box
  * Command Button
  * Drag-and-Drop
  * Drop-Down List
  * Edit Box
  * Hyperlink
  * List Box
  * Map
  * Meter
  * Month Calendar
  * OCX Container
  * OLE Container
  * Output Box
  * Picture
  * Radio Group
  * Slider
  * Spin Button
  * TabEx
  * Tree

**Related Information**  

Background Image

Representation