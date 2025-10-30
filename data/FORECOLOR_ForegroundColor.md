[📋 Table of Contents](../toc.md)

---

# Foreground Color

The Foreground Color (ForeColor) property specifies the color to use as the foreground (usually the text color).

"ForeColor=ColorName | HexColorNumber"

Value  |  Description  
---|---  
ColorName |  Name of a web color or system color. For more information, see Standard Colors.  
HexColorNumber |  Hexadecimal number (prefixed by a hash mark) of a color. For example: #D90E1A.  
RGBColor |  RGB (Red Green Blue) numeric values in the form R,G,B. For example 255,0,0  
  
## Usage

Dynamic? |  Yes for widgets, No for menus and area frames  
---|---  
Supported in Grid? |  Depends on widget  
Dependencies: |  Depends on widget. See Dependencies and Limitations.  
  
## Description

Uniface follows Windows behavior in applying colors. Depending on the Windows version and the widget, the color may not always be applied. The color determined by the theme may takes precedence over the foreground and background color values.

When set dynamically, all widgets accept the property, but some will ignore it. For example, forecolor is not supported for radio group and check box widgets because Microsoft Windows does not allow the text of the underlying control to be changed. 

For menus and area frames, this is a static property that can only be set in the initialization file (usys.ini). For more information, see Menu and [[areaframes]](_areaframes__3845233F7819428F9D5AEBB7A137A884.html "The \[areaframes\] section is used to set properties for area frames in Form and Report components.").

For entity-level widgets, you can use $entityproperties or $CurEntProperties to set or get the property and its value. For more information, see [$entityproperties](entityproperties.md "Return or set the current widget properties of an entity.") and [$CurEntProperties](CurEntProperties.md "Sets properties for an inner entity within the current occurrence of its parent entity.").

For field-level widgets, you can use $properties or $fieldproperties to set or get the property and its value. For more information, see [$properties](properties.md "Return or set the current widget properties of a field.") and [$fieldproperties](fieldproperties.md "Return or set the current widget properties of an instance of a field.").

## Dependencies and Limitations

For command buttons, this property is applied only when Representation is set to Uniface. 

For labels and widgets that support the Inherit Colors property, if Inherit Colors is set to true, the widget inherits its foreground and background color from the entity. For more information, see Inherit Colors.

Avoid combining Uniface index colors with the Foreground and Background properties. 

For example, if you have set the Foreground and Background colors, you should not use curoccvideo or fieldvideo because these statements set an index color. When the item loses focus, the color is restored to the default index color, not to the Foreground and Background colors. 

## Example: Setting Widget Colors in Proc

The following code example builds a list of properties (vProperties) and assigns them to the widget of field FLD1:

     putitem/id vProperties,"backcolor","lightskyblue"
    putitem/id vProperties,"forecolor","#000000"
    $fieldproperties(FLD1)=vProperties

The widget now has a light blue background and black foreground (text).

## Applies To

  * Menu Objects
  * [Area Frames](areaAndLineFrames.md "Area frames are rectangles that can be used to group, separate, or decorate the contents of a form or report component.")
  * [Default Entity Widget](DefEntityWin.md "In Form components on Windows, when Widget Type = none, the entity uses a multi-occurrence list \(with a minimum of one occurrence\) as the default entity-level widget.")

Field-level widgets:

  * [Check Box](Check_box.md "The check box widget enables the user to select one of two or three previously defined values.")
  * [Color Box](ColorBox.md "The color box widget enables you to enter a color as a color name or RGB value.")
  * [Color List](ColorList.md "The color list widget displays a list of system or Web colors for selection.")
  * [Combo Box](Combo_box.md "The combo box widget that allows users to select one item from a previously defined list, or enter their own data instead.")
  * [Command Button](Command_button.md "The command button widget is a control that activates the Detail trigger of the associated field, usually when the user clicks the button with the mouse cursor.")
  * [Drop-Down List](Drop_down_list.md "The drop-down list widget allows the user to select one value from a list of alternative choices.")
  * [Edit Box](Edit_box.md "The edit box widget represents a text field and can be used to display and enter data.")
  * Hyperlink
  * List Box
  * Meter
  * Month Calendar
  * Output Box
  * Radio Group
  * Spin Button
  * TabEx
  * Tree

**Related Information**  

Representation