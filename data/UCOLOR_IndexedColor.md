[📋 Table of Contents](../toc.md)

---

# Color

Color code of a Uniface index color, which represents a combination of background and foreground colors

Attribute |  Value  
---|---  
Physical Property Name| UColor  
Property Type| indexed color  
Dynamic?| No  
Default| 0  
Value |  Meaning  
---|---  
0 | Current Microsoft system colors (Windows only)  
0 through 63| Number representing an index color combination  
No| Do not use index colors.   
  
## Description

![Note icon](../images/note_icon.gif)Note: The Color property is useful for compatibility with older Uniface applications but is not recommended for new applications. Use the Foreground Color and Background Color properties instead. Depending on the object, other color properties are also available. For more information, see [Background Color](BACKCOLOR_BackgroundColor.md "The Background Color \(BackColor\) property determines the color to use as the background of the object."), [Foreground Color](FORECOLOR_ForegroundColor.md "The Foreground Color \(ForeColor\) property specifies the color to use as the foreground \(usually the text color\)."), and [Gradient Fill Style](BackcolorFill.md "The Gradient Fill Style \(BackColorFill\) property determines whether the background color is solid, or graduated from light to dark.").

If no Color is selected (Color=No), the object inherits colors from its parent. If none of its parent objects have a color defined, it is assigned to colors determined by the operating system. See Color=No.

When a Color is selected for an object, that color identified by the index number is applied. However, this is subject to a number of restrictions:

  * Uniface provides a default set of color definitions. However, these definitions may be changed in the runtime environment, so it is possible that the actual color displayed may not be the color combination selected in the Development Environment. For more information, see Uniface Index Colors.

  * Uniface follows Windows behavior in applying colors. Depending on the Windows version and the object, the color may not always be applied. 

  * For entity and area frames, setting Color overrides _all_ properties that may be set in for the object in the initialization file, including BorderType and colors. 

  * For entities and fields, Color can be overridden by setting the Foreground Color and Background Color properties in the properties dialog, or in Proc. 

![Caution icon](../images/caution_icon.jpg)Caution:

Avoid combining Uniface index colors with the Foreground and Background properties. For example, if you have set the Foreground and Background colors, you should not use curoccvideo or fieldvideo because these statements set an index color. When the item loses focus, the color is restored to the default index color, not to the Foreground and Background colors. 

  * The initialization settings SystemColors and ColorZero also influence the color handling of objects. For more information, see [SystemColors](SYSTEMCOLORS.md "Enables the use of default system colors as the foreground and background colors in forms.") and [ColorZero](COLORZERO.md "Enables the use of default system colors as the foreground and background colors for objects on forms.").

  * The initialization setting ColorNo causes labels and widgets for which Color is No to be printed with a transparent background. For more information, see [ColorNo](ColorNoTransparency.md "Determines whether the background of labels and widget with the Color property set to No are printed on a transparent background, or a white, non-transparent background.").

## Color=No

When Color is set to No, the object does not use Uniface index colors, but inherits colors from its parent. If none of its parent objects have a color defined (by the Color, or Background Color and Foreground Color properties), it is assigned to colors determined by the operating system. 

A label that has Color set to No uses the background color of its parent entity or form. This color is used even if the underlying form has a bitmap. To have the image visible under the label, you must also set the Transparency property to true, either for the specific label, or in the usys.ini for all labels. For more information, see [Transparency](Transparency.md "Determines whether the widget is transparent so that the underlying color or image of the form or entity is visible.").

Setting Color to No, can also affect how labels and widgets are printed. 

  * Labels inherit the index color of the parent entity or form. If the parent entity or form (or both) also have the Color property set to No, the label is printed on a white, non-transparent background.

  * Widgets have the Color property set to No, use the Background Color. If this is not defined, the widget is printed on a white or grey non-transparent background. The color depends on the widget and whether the printing is in black and white or color. 

To ensure that the background of these objects is transparent, set the ColorNo initialization setting to Transparent. For more information, see [ColorNo](ColorNoTransparency.md "Determines whether the background of labels and widget with the Color property set to No are printed on a transparent background, or a white, non-transparent background.").

## Applies To

  * [Label](Label.md "A label object displays text on a component.")
  * [Area Frames](areaAndLineFrames.md "Area frames are rectangles that can be used to group, separate, or decorate the contents of a form or report component.")
  * [Default Entity Widget](DefEntityWin.md "In Form components on Windows, when Widget Type = none, the entity uses a multi-occurrence list \(with a minimum of one occurrence\) as the default entity-level widget.")
  * [Forms](formComponents.md "Form components provide the user interface for Windows applications. They are always executed on the local client system and can be modal \(form retains focus until it is closed\) or non-modal \(users can switch focus to other forms\). They can also be used for character-based applications.")

**Related Information**  

Uniface Index Colors