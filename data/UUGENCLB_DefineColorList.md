[📋 Table of Contents](../toc.md)

---

# Define Color List Properties

Define the properties for tis color list widget

For more information on color lists, see [Color List](ColorList.md "The color list widget displays a list of system or Web colors for selection.")

## Fields

Table 1. Color List Properties Property  |  Physical name  |  Dynamic?   
---|---|---  
[3-D Effect](3D_3DEffect.md "Indicates whether a 3D effect is applied to a frame around the widget at run time.") |  3D |  No   
[Attach to Window Border](ATTACH_AttachToWindowBorder.md "The Attach to Window Border \(Attach\) widget property attaches the widget \(or area frame\) to one or more form window borders or split bars at runtime. This allows the element to be resized or moved when the window is resized or a split bar moved.") |  Attach |  Yes   
[Background Color](BACKCOLOR_BackgroundColor.md "The Background Color \(BackColor\) property determines the color to use as the background of the object.") |  BackColor |  Yes   
[Gradient Fill Style](BackcolorFill.md "The Gradient Fill Style \(BackColorFill\) property determines whether the background color is solid, or graduated from light to dark.") |  BackColorFill |  Yes  
[Active Background Color](ColorSelect.md "The Active Background Color \(BackColorSelect\) property defines the background color of a tab, menu item, or panel button when it has been selected.") |  BackColorSelect |  Yes  
[Bottom Line](Underline.md "If enabled, displays the field with an underline rather than a frame border.") |  BottomLine |  Yes   
[Color Type](ColorType.md "Type of color definition to use") |  ColorType |  Yes   
[Foreground Color](FORECOLOR_ForegroundColor.md "The Foreground Color \(ForeColor\) property specifies the color to use as the foreground \(usually the text color\).") |  ForeColor |  Yes   
[Active Foreground Color](ForecolorSelect.md "The Active Foreground Color \(ForecolorSelect\) property defines the color of the label text when the button, tab, or menu item is selected.") |  ForeColorSelect |  Yes  
[Frame](FRAME_Frame.md "Determines whether a border is displayed around the widget at run time.") |  Frame |  No   
[Label Font](LABELFONT_LabelFont.md "Font for the label associated with this widget, and the tool tip text.") |  LabelFont |  No   
[Widget Font](FONT_WidgetFont.md "The Widget Font \(Font\) property determines the font used to display the text in this widget.") |  Font |  Yes   
|  [AttachMargin](AttachMargin.md "Size of the margin, on all sides of the widget, when it is attached to at least one window border.") |  Yes  
|  [PopupRect](PopupRect.md "Defines a rectangle to use as an anchor for a popup form, in character cells or pixels.") |  Yes   
  
## How to

  * [Setting Widget Properties](settingWidgetProperties.md "Widget properties can be specified in the application .ini file, in the application model, in components \(and their templates\), and in Proc and JavaScript.")

**Related Information**  

[Color Handling](colorHandling.md "The objects that make up an application's user interface have color properties that determine foreground and background colors. These properties can be set in the Uniface Development Environment when defining each object, but they can also be set dynamically using Proc. Depending on the property, you can specify an object's color as a system color name, Web color name, or RGB value \(expressed as decimal or hexidecimal values\).")