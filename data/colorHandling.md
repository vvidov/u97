[📋 Table of Contents](../toc.md)

---

# Color Handling

The objects that make up an application's user interface have color properties that determine foreground and background colors. These properties can be set in the Uniface Development Environment when defining each object, but they can also be set dynamically using Proc. Depending on the property, you can specify an object's color as a system color name, Web color name, or RGB value (expressed as decimal or hexidecimal values). 

You can influence the color of an object in the following ways:

  * Declaratively, using the object's Define Properties dialog box or the component editor:

    * For widgets and HTML controls, the Foreground Color and Background Color properties specify the color to use for each. The values of these properties override the value of the Color property, as long as Color is set to No, or when they are set in Proc.

    * For entities and fields, the Color property specifies a Uniface index color, which represents a combination of foreground and background colors. 

  * Procedurally, using Proc functions ($properties, $fieldproperties, and $windowproperties) to set and get a component, entity, or field's widget color properties.

  * In deployment, using the application's .ini file to:

    * Assign default colors to widgets, panels, and toolbars

    * Define the Uniface color combinations

![Note icon](../images/note_icon.gif)Note: Uniface follows Windows behavior in applying colors. Depending on the Windows version and the widget, the color may not always be applied. For example, on Windows Vista, the color determined by the theme takes precedence over these property values.

![Note icon](../images/note_icon.gif)Note: The Color property is useful for compatibility with older Uniface applications but is not recommended for new applications.

You can add color handling functionality to your own application using the Color Box and Color List widgets (enabling the user to enter or select a color from a list) and the colorbox Proc statement (which starts the Microsoft Windows Color dialog box for the user to select a color).

**Subtopics**

  * Standard Colors  
Uniface supports standard color definitions including system colors as defined by the operating system, Web colors defined by the W3C, and RGB (red-green-blue) colors expressed in hex or decimal numbers. Any of these color definitions can be used when defining the value of foreground and background colors of components, widgets, panels, and toolbars. 
  * Uniface Index Colors  
Uniface index colors are combinations of foreground an background colors that are identified by a color code, a number from 0 to 63.
  * Color Inheritance  
It is possible to explicitly define background and foreground colors for most objects. If you do not explicitly define a color, the actual color used depends on the type of object, and on the Inherit Colors and Transparency properties (where applicable). 
  * Video Attributes  
Video attributes determine the Uniface index colors used in an application, and additional attributes such as bold, blink, bright and underline used character mode that can be used to highlight current fields and occurrences.

**Properties**  

Foreground Color

[Background Color](BACKCOLOR_BackgroundColor.md "The Background Color \(BackColor\) property determines the color to use as the background of the object.")

Color

**Widgets**  

[Color Box](ColorBox.md "The color box widget enables you to enter a color as a color name or RGB value.")

Color List

**Proc**  

[colorbox](colorbox.md "Start the Microsoft Windows Color dialog box")

[$properties](properties.md "Return or set the current widget properties of a field.")

[$fieldproperties](fieldproperties.md "Return or set the current widget properties of an instance of a field.")

[$windowproperties](windowproperties.md "Set or return the current window properties of a form instance.")