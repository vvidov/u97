[📋 Table of Contents](../toc.md)

---

# Command Button

The command button widget is a control that activates the Detail trigger of the associated field, usually when the user clicks the button with the mouse cursor. 

Characteristic |  Description  
---|---  
Logical Widget Name: |  CommandButton  
Physical Widget Default Definition:  |  ucmdbutton  
Standard Triggers: |  Detail (Field)  
Extended Triggers: |  None  
Supported in Grid?: |  Yes  
Supports MSAA?: |  Yes, for Representation=Windows. For more information, see [Accessibility](Accessiblity.md "Causes Uniface applications to return a technical name for supported field widgets. This can be used by testing tools to enable automated testing.").  
  
## Widget Properties

Table 1. Command Button Widget Properties Property |  Physical name |  Dynamic? |  Description  
---|---|---|---  
**General**  
Role |  Role |  Yes |  Determines how the button is activated (by clicking it, pressing Enter, or pressing Escape)  
Representation |  Representation |  Yes, only if the command button has not yet been displayed |  Appearance of the command button when running on the Microsoft Windows operating system. The Uniface representation provides more customization options.  
Horizontal Alignment1 |  Halign |  Yes |  Horizontal alignment of text or image.   
Vertical Alignment 1 |  Valign |  Yes |  Vertical alignment of text or image.  
Vertical Position |  Vposition |  No |  Vertical alignment of the button in the available space.  
Vertical Button Size |  Vsize |  No |  Height of the command button as a percentage of its normal size.  
Horizontal Scaling 1 |  Hscale |  Yes |  Determines how the image is scaled horizontally.  
Vertical Scaling 1 |  Vscale |  Yes |  Determines how the image is scaled vertically.  
Preserve Aspect Ratio 1 |  PreserveAspect |  Yes |  Determines whether the aspect ratio of the image is preserved.   
[Auto Label](AUTOLABEL_AutoLabel.md "The Auto Label widget property determines whether the label for the command button is automatically updated when a new glyph is loaded.") |  AutoLabel |  Yes |  Determines whether Uniface automatically updates the label for the command button when a new glyph is loaded.   
[Attach to Window Border](ATTACH_AttachToWindowBorder.md "The Attach to Window Border \(Attach\) widget property attaches the widget \(or area frame\) to one or more form window borders or split bars at runtime. This allows the element to be resized or moved when the window is resized or a split bar moved.") |  Attach |  Yes |  Attaches the widget to one or more edges of the form, form window border, or split bar at run time.   
Switch Palette 1 |  SwitchPalette |  Yes |  Determines whether the image's own color palette is used.  
Transparency |  Transparency |  Yes |  Determines whether the background is transparent when the underlying form or entity has a background color or image.   
[Act on Each Click](ActOnEachClick.md "Determine how Uniface handles double-clicking a command button.") |  ActOnEachClick |  No |  Determines whether Uniface executes the Detail trigger again if the button is clicked while Uniface is busy.   
Tool Tip 1 |  ToolTip |  Yes |  Determines whether a tool tip is displayed when the cursor hovers over the command button or an enabled polygon.  Only applicable if the field value is a glyph.  
Tool Tip Text |  ToolTipText |  Yes |  Text to be displayed when the cursor is positioned over the widget. Overrides the Tool Tip property.  
Mouse Pointer |  Cursor |  Yes |  Image to be used on mouse roll-over  
Widget Font |  Font |  Yes |  Font used to display the text in this widget.  
Label Font |  LabelFont |  Yes |  Font for the label associated with this widget.  
Label Image Alignment1 |  ImageLabelAlign |  No |  Position of the image relative to the label text, when the tab or button label specifies both an image and a text   
Label Image Size ( Image Size)1 |  ImgSize |  No |  Size used to display an image in widgets and menu items, when both an image and text are defined for the value.  
Decoration (CHUI only) |  Decoration |  No |  Determines whether the widget is displayed in brackets. Applicable only in character mode.  
|  [AttachMargin](AttachMargin.md "Size of the margin, on all sides of the widget, when it is attached to at least one window border.") |  Yes |  Size of the margin, on all sides of the widget, when it is attached to at least one window border.  
|  PopupRect |  Yes  |  Defines a rectangle to use as position reference for a popup form, in character cells or pixels.  
|  Padding 1 |  Yes  |  Size of the padding around the label content of a command button or TabEx tab, in pixels.  
**Colors** |  |  |    
[Background Color](BACKCOLOR_BackgroundColor.md "The Background Color \(BackColor\) property determines the color to use as the background of the object.")1 |  BackColor |  Yes |  Color of the button  
Foreground Color 1 |  ForeColor |  Yes |  Color of the button text  
[Active Background Color](ColorSelect.md "The Active Background Color \(BackColorSelect\) property defines the background color of a tab, menu item, or panel button when it has been selected.") |  BackColorSelect |  Yes |  Color of the background when the button is selected.  
Active Foreground Color 1 |  ForeColorSelect |  Yes |  Color of the text when the button is selected.  
[Hover Background Color](ColorHover.md "The Hover Background Color property defines the color of a tab or panel button when the mouse hovers over it.") |  BackColorHover |  Yes |  Color of the background when the mouse cursor rests on the button  
Hover Foreground Color 1 |  ForeColorHover |  Yes |  Color of the text when the mouse cursor hovers over the button  
[Focus Background Color](BackColorFocus.md "The Focus Background Color \( BackColorFocus\) specifies the color of the background when the button field has focus.") |  BackColorFocus |  Yes |  Color of the background when the button field has focus  
Focus Text Color 1 |  ForeColorFocus |  Yes |  Color of the text when the button field has focus  
[Gradient Fill Style](BackcolorFill.md "The Gradient Fill Style \(BackColorFill\) property determines whether the background color is solid, or graduated from light to dark.")1 |  BackColorFill |  Yes |  Determines whether the background color is styled with a flat or gradient color.  
**Images**  
Default Image 1 |  ImgDefault |  Yes |  Default image displayed when the button does not have focus or is in its depressed state.  
[Active Image](AcitveImage_ImgSelect.md "The ImgSelect \(Active Image\) property specifies the image to use when the button, tab, or menu item is selected.") 1 |  ImgSelect |  Yes |  Image displayed when the button is clicked.  
Hover Image 1 |  ImgHover |  Yes |  Image displayed when the mouse cursor hovers over the button.  
Focus Image 1 |  ImgFocus |  Yes |  Image displayed when the button field has focus.  
**Frames** |  |  |    
Frame Type 1 |  FrameType |  Yes |  Determines whether the command button is displayed as a flat button or a 3D button.   
Frame Width 1 |  FrameWidth |  Yes |  Width of the outer border around the command button.  
Frame Color 1 |  FrameColor |  Yes |  Color of the outer border of the button. When a button has FrameType=3D , the button gets this color when it has focus.   
  
1 This property is supported only when Representation is set to Uniface. 

## Description

A command button is often defined for a boilerplate or control field (as defined in the Characteristics property). 

You can disable a command button using the DIM syntax definition. The contents of a disabled command button appear dimmed. 

A command button can have an image instead of, or in addition to, text. For more information, see [Internalized Labels](LABELS_F6D6769CB14E92E72E3CAE90AA6C4FC5.html#concept_F6D6769CB14E92E72E3CAE90AA6C4FC5__section_82B8DFF05D7F4822AF92B0E1C93B4F22). However images are not supported on command buttons in the grid widget. 

If the Representation property is set to Uniface, you have much greater control over the appearance of the button. For example, you can:

  * Control the alignment of the button text and image

  * Set background and foreground colors for the button, and change the color of the button text depending on the state.

  * Display an image in the button, either with or without text.

  * Completely replace the representation of the button with an image, and use different images depending on the button state

  * Give the button a flat appearance, commonly seen in Windows 8 (and higher) and mobile applications.

## Activating the Detail Trigger

Enter Proc code in the field's Detail trigger to program the action associated with the command button. Clicking an associated label does not activate the Detail trigger, it only gives focus to the command button. 

The following actions activate the Detail trigger for a command button: 

  * Clicking the command button 

  * Activating an access key, defined for the command button 

  * Pressing a key that is recognized as the default or cancel key, while the button has focus. For more information, see Role. 

The keypadenteraccess switch in the [upi] section of the .ini file, controls whether the keypad Enter key activates the default button. 

## Character Mode

In character mode, the button is drawn on a component as a normal, non-editable, one-line text field. This height is used even if it has been drawn as more than one line high. If the field does not contain data, the widget shows the characters defined for the VIEW_PUSH_NULL device translation table mnemonic. 

In character mode, only the Decoration property is applicable.

## Example: Setting Properties in Proc

The following code sets the value and properties of a command button. 

![Note icon](../images/note_icon.gif)Note: The Data Type of FLD2 must be String, even though the button will display an image, because the text is also displayed. 

     ;Execute trigger
    variables
     string vProps
    endvariables
    
    FLD2="@save.png!Save" ![Reference to callout number 1](../images/zzCallout1.png)
    
    putitem/id vProps, "representation", "uniface" ![Reference to callout number 2](../images/zzCallout2.png)
    putitem/id vProps, "imgsize", "IMG_large" 
    putitem/id vProps, "ImageLabelAlign", "top" 
    putitem/id vProps, "frametype","flat"
    putitem/id vProps, "framecolor","turquoise"
    
    $properties(FLD2) = vProps ![Reference to callout number 3](../images/zzCallout3.png)
    edit

![Callout number 1](../images/zzCallout1.png)|  Assign both an image and text as the field value by defining a list with GOLD ! (exclamation mark) as the separator.  
---|---  
![Callout number 2](../images/zzCallout2.png)|  Create a list of widget properties that define the size and alignment of the image, and the frame type and color. The Representation property must be set to uniface when images are used.  
![Callout number 3](../images/zzCallout3.png)|  Assign the properties to the command button.   
  
Figure 1. Result  
![Command Button with large image positioned above text](../images/flatButtonWithImage.png)

**Related Information**  

Defining Command Buttons

KeyPadEnterAccess