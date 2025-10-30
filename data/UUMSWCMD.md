[📋 Table of Contents](../toc.md)

---

# Define Command Button Properties

Define the properties of the command button.

For information on command buttons, see [Command Button](Command_button.md "The command button widget is a control that activates the Detail trigger of the associated field, usually when the user clicks the button with the mouse cursor.").

## Fields

Table 1. Command Button Widget Properties Property |  Physical name |  Dynamic? |  Description  
---|---|---|---  
**General**  
[Role](ROLE.md "The Role widget property determines how the button is activated \(by clicking it, pressing Enter, or pressing Escape\).") |  Role |  Yes |  Determines how the button is activated (by clicking it, pressing Enter, or pressing Escape)  
[Representation](REPRESENTATION_1.md "The Representation widget property determines the appearance of the command button when running on the Microsoft Windows operating system.") |  Representation |  Yes, only if the command button has not yet been displayed |  Appearance of the command button when running on the Microsoft Windows operating system. The Uniface representation provides more customization options.  
[Horizontal Alignment](HALIGN_HorizontalAlignment.md "The Horizontal Alignment \(Halign\) property determines the how the text or image is aligned in the widget, entity, or window.")1 |  Halign |  Yes |  Horizontal alignment of text or image.   
Vertical Alignment 1 |  Valign |  Yes |  Vertical alignment of text or image.  
Vertical Position |  Vposition |  No |  Vertical alignment of the button in the available space.  
Vertical Button Size |  Vsize |  No |  Height of the command button as a percentage of its normal size.  
[Horizontal Scaling](HSCALE_HorizontalScaling.md "The Horizontal Scaling \(Hscale\) property determines how the image is horizontally scaled; valid only for Image data types.") 1 |  Hscale |  Yes |  Determines how the image is scaled horizontally.  
Vertical Scaling 1 |  Vscale |  Yes |  Determines how the image is scaled vertically.  
[Preserve Aspect Ratio](PRESERVEASPECT_PreserveAspectRatio.md "The Preserve Aspect Ratio \(PreserveAspect\) whether the aspect ratio of the image is preserved at all times") 1 |  PreserveAspect |  Yes |  Determines whether the aspect ratio of the image is preserved.   
[Auto Label](AUTOLABEL_AutoLabel.md "The Auto Label widget property determines whether the label for the command button is automatically updated when a new glyph is loaded.") |  AutoLabel |  Yes |  Determines whether Uniface automatically updates the label for the command button when a new glyph is loaded.   
[Attach to Window Border](ATTACH_AttachToWindowBorder.md "The Attach to Window Border \(Attach\) widget property attaches the widget \(or area frame\) to one or more form window borders or split bars at runtime. This allows the element to be resized or moved when the window is resized or a split bar moved.") |  Attach |  Yes |  Attaches the widget to one or more edges of the form, form window border, or split bar at run time.   
[Switch Palette](SwitchPalette.md "The Switch Pallette widget property determines whether the image's own color palette is used or whether the current palette, which may be determined elsewhere, is used.") 1 |  SwitchPalette |  Yes |  Determines whether the image's own color palette is used.  
[Transparency](Transparency.md "Determines whether the widget is transparent so that the underlying color or image of the form or entity is visible.") |  Transparency |  Yes |  Determines whether the background is transparent when the underlying form or entity has a background color or image.   
[Act on Each Click](ActOnEachClick.md "Determine how Uniface handles double-clicking a command button.") |  ActOnEachClick |  No |  Determines whether Uniface executes the Detail trigger again if the button is clicked while Uniface is busy.   
[Tool Tip](ToolTip.md "The Tool Tip widget property determines whether a tool tip is displayed when the cursor hovers over the command button or an enabled polygon. This property can only be used if the field contains a glyph.") 1 |  ToolTip |  Yes |  Determines whether a tool tip is displayed when the cursor hovers over the command button or an enabled polygon.  Only applicable if the field value is a glyph.  
[Tool Tip Text](ToolTipText.md "The Tool Tip Text property specifies the text to be displayed when the cursor hovers over the widget.") |  ToolTipText |  Yes |  Text to be displayed when the cursor is positioned over the widget. Overrides the Tool Tip property.  
[Mouse Pointer](Cursor.md "The Mouse Pointer \(Cursor\) widget property specifies the image to be used on mouse roll-over.") |  Cursor |  Yes |  Image to be used on mouse roll-over  
[Widget Font](FONT_WidgetFont.md "The Widget Font \(Font\) property determines the font used to display the text in this widget.") |  Font |  Yes |  Font used to display the text in this widget.  
[Label Font](LABELFONT_LabelFont.md "Font for the label associated with this widget, and the tool tip text.") |  LabelFont |  Yes |  Font for the label associated with this widget.  
[Label Image Alignment](ImageLabelAlign.md "The Label Image Alignment property defines the position of the image relative to the label text, when the tab or button label specifies both an image and a text..")1 |  ImageLabelAlign |  No |  Position of the image relative to the label text, when the tab or button label specifies both an image and a text   
Label Image Size ( [Image Size](menuImgSize.md "Defines the size used to display an image in widgets and menu items, when both an image and text are defined for the value."))1 |  ImgSize |  No |  Size used to display an image in widgets and menu items, when both an image and text are defined for the value.  
[Decoration](Decoration.md "The Decoration widget property specifies whether the widget is displayed in brackets; it is applicable only in character mode.") (CHUI only) |  Decoration |  No |  Determines whether the widget is displayed in brackets. Applicable only in character mode.  
|  [AttachMargin](AttachMargin.md "Size of the margin, on all sides of the widget, when it is attached to at least one window border.") |  Yes |  Size of the margin, on all sides of the widget, when it is attached to at least one window border.  
|  [PopupRect](PopupRect.md "Defines a rectangle to use as an anchor for a popup form, in character cells or pixels.") |  Yes  |  Defines a rectangle to use as position reference for a popup form, in character cells or pixels.  
|  [Padding](padding.md "Size of the padding around the label content of a command button or TabEx tab, in pixels.") 1 |  Yes  |  Size of the padding around the label content of a command button or TabEx tab, in pixels.  
**Colors** |  |  |    
[Background Color](BACKCOLOR_BackgroundColor.md "The Background Color \(BackColor\) property determines the color to use as the background of the object.")1 |  BackColor |  Yes |  Color of the button  
[Foreground Color](FORECOLOR_ForegroundColor.md "The Foreground Color \(ForeColor\) property specifies the color to use as the foreground \(usually the text color\).") 1 |  ForeColor |  Yes |  Color of the button text  
[Active Background Color](ColorSelect.md "The Active Background Color \(BackColorSelect\) property defines the background color of a tab, menu item, or panel button when it has been selected.") |  BackColorSelect |  Yes |  Color of the background when the button is selected.  
[Active Foreground Color](ForecolorSelect.md "The Active Foreground Color \(ForecolorSelect\) property defines the color of the label text when the button, tab, or menu item is selected.") 1 |  ForeColorSelect |  Yes |  Color of the text when the button is selected.  
[Hover Background Color](ColorHover.md "The Hover Background Color property defines the color of a tab or panel button when the mouse hovers over it.") |  BackColorHover |  Yes |  Color of the background when the mouse cursor rests on the button  
[Hover Foreground Color](ForeColorHover.md "The Hover Text Color \(ForeColorHover\) widget property specifies the color of the text when the mouse cursor hovers over the widget.") 1 |  ForeColorHover |  Yes |  Color of the text when the mouse cursor hovers over the button  
[Focus Background Color](BackColorFocus.md "The Focus Background Color \( BackColorFocus\) specifies the color of the background when the button field has focus.") |  BackColorFocus |  Yes |  Color of the background when the button field has focus  
[Focus Text Color](ForeColorFocus.md "The Focus Text Color \(ForeColorFocus\) specifies the color of the text when the button field has focus.") 1 |  ForeColorFocus |  Yes |  Color of the text when the button field has focus  
[Gradient Fill Style](BackcolorFill.md "The Gradient Fill Style \(BackColorFill\) property determines whether the background color is solid, or graduated from light to dark.")1 |  BackColorFill |  Yes |  Determines whether the background color is styled with a flat or gradient color.  
**Images**  
[Default Image](ImgDefault.md "The Default Image \(ImgDefault\) widget property specifies the image to use for the button or tab.") 1 |  ImgDefault |  Yes |  Default image displayed when the button does not have focus or is in its depressed state.  
[Active Image](AcitveImage_ImgSelect.md "The ImgSelect \(Active Image\) property specifies the image to use when the button, tab, or menu item is selected.") 1 |  ImgSelect |  Yes |  Image displayed when the button is clicked.  
[Hover Image](ImgHover.md "The Hover Image widget property specifies the image to use when the mouse cursor hovers over the button or tab.") 1 |  ImgHover |  Yes |  Image displayed when the mouse cursor hovers over the button.  
[Focus Image](ImgFocus.md "The Focus Image specifies the image displayed when the button field has focus.") 1 |  ImgFocus |  Yes |  Image displayed when the button field has focus.  
**Frames** |  |  |    
[Frame Type](prpFrameType.md "Controls the appearance of the frame around the widget.") 1 |  FrameType |  Yes |  Determines whether the command button is displayed as a flat button or a 3D button.   
[Frame Width](FrameWidth.md "Width of the border around the widget in pixels. Default is 1 pixel.") 1 |  FrameWidth |  Yes |  Width of the outer border around the command button.  
[Frame Color](FrameColor.md "The FrameColor widget property determines the color of the frame around the widget, if a frame is specified.") 1 |  FrameColor |  Yes |  Color of the outer border of the button. When a button has FrameType=3D , the button gets this color when it has focus.   
  
1 This property is supported only when Representation is set to Uniface. 

## How to

[Defining Command Buttons](usingCommandButtons.md "Command buttons enable the user to perform specific actions. They should only be used in form components, not in reports.")