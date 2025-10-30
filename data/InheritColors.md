[📋 Table of Contents](../toc.md)

---

# Inherit Colors

Determines whether the background and foreground colors of the parent entity or form are inherited from a parent object.

Value |  Description  
---|---  
True |  Inherit the colors using the search order for colors. For more information, see [Color Inheritance](colorInheritance.md "It is possible to explicitly define background and foreground colors for most objects. If you do not explicitly define a color, the actual color used depends on the type of object, and on the Inherit Colors and Transparency properties \(where applicable\)."). If no colors are found, use Windows system colors.  
False (default) |  Do not inherit colors. If no colors are set, use the Windows system colors.  
Attribute |  Value  
---|---  
Physical Property Name| InheritColors  
Property Type| boolean  
Dynamic?| No for labels; Yes for widgets  
Default value| False  
  
## Applies To

  * [Check Box](Check_box.md "The check box widget enables the user to select one of two or three previously defined values.")
  * [Edit Box](Edit_box.md "The edit box widget represents a text field and can be used to display and enter data.")
  * Radio Group
  * Label

## Description

If a color is specified for the widget or label, this color is applied. However, if no color is defined, and Inherit Colors is true, Uniface applies the first color definition it encounters in its color inheritance search path. 

## Compatiblity

If Inherit Colors is set to true, there may be some differences in labels and widget colors between Uniface 8 and Uniface 9. This can occur because:

  * Form Texts in Uniface 8 are migrated to labels in Uniface 9. If Color is set to No, they automatically inherit the parent foreground and background colors. Formerly, they only inherited the background color.

  * It is possible to set both the Foreground Color (ForeColor) and Background Color (BackColor) of entities and forms using $entityproperties and $windowproperties. Formerly, it was only possible to set the background color.

## Setting InheritColors for Widgets

To set the Inherit Colors property:

  * In Proc, use $fieldproperties; for example, `$fieldproperties(MyField,"InheritColors")="InheritColors=true"`

  * In the Development Environment, set the Inherit Colors widget property.

  * In the usys.ini file, edit the widget definition; for example:

EditBox=ueditbox(font=editfont;autoselect=on;dimmedbackcolor=off; `inheritcolors=true`)

## Setting InheritColors for Labels

For labels, it is only possible to set InheritColors in the usys.ini file. This sets it for all labels in the application. It is not possible to set InheritColors for individual labels.

     .L=ulabel(transparency=off;labelfont=label;InheritColors=true)

**Related Information**  

Color

Label Font

[Color Handling](colorHandling.md "The objects that make up an application's user interface have color properties that determine foreground and background colors. These properties can be set in the Uniface Development Environment when defining each object, but they can also be set dynamically using Proc. Depending on the property, you can specify an object's color as a system color name, Web color name, or RGB value \(expressed as decimal or hexidecimal values\).")

[Color Inheritance](colorInheritance.md "It is possible to explicitly define background and foreground colors for most objects. If you do not explicitly define a color, the actual color used depends on the type of object, and on the Inherit Colors and Transparency properties \(where applicable\).")