[📋 Table of Contents](../toc.md)

---

# Drop-Down List

The drop-down list widget allows the user to select one value from a list of alternative choices. 

Characteristic |  Description  
---|---  
Logical Widget Name: |  DropDownList   
Physical Widget Default Definition:  |  DropDownList=udropdownlist(font=listfont;forcefit=on;dimmedbackcolor=off;v8_printing=on)   
Standard Triggers: |  Value Changedactivated when the user selects an item in the list  
Extended Triggers: |  None  
Supported in Grid?: |  Yes  
  
## Description

A drop-down list is a physical field that contains one value from a list of alternative choices. Use drop-down lists when you want users to select a value or its representation from a predefined ValRep list at run time. 

Each time the user selects an item from a drop-down list, Uniface sets the field to the value associated with the selected item and activates the Value Changed trigger for that field. 

You can select only one item at a time from a drop-down list, and you cannot edit the items. If you enter a character in a drop-down list, Uniface starts a speed search for an item that begins with that character.

![Note icon](../images/note_icon.gif)Note: The ^REM_FIELD structure editor function has no effect on a list box. If you want to define an empty string value as one of the items in the list, enter a representation without a corresponding value. You can test for empty string values by testing for an empty string (""). 

If UPC (uppercase) or LOC (lowercase) are specified in the syntax definition of a drop-down list, Uniface ignores the case of the characters that you enter in the field, searches for the same characters in the associated ValRep list, and returns the specified string in uppercase or lowercase, as appropriate. 

## Character Mode

In character mode, the drop-down list widget is displayed as a field frame, with the last position of the field showing the VIEW_DROPDOWN character. The currently selected option is displayed in the field. If the current option is too long, it is truncated. 

If there is not enough room on the component to display all the options, the VIEW_MOREUP or VIEW_MOREDOWN characters are displayed. The VIEW_MOREUP character is displayed in the upper right-hand corner of the widget if there are more options above the top one displayed. The VIEW_MOREDOWN character is displayed in the lower right corner of the widget if there are more options below the bottom one displayed. The VIEW_MOREUP and VIEW_MOREDOWN characters are displayed in inverse. For more information, see [Character Mode Widget Mnemonics](Character_mode_widget_appearance.md "These mnemonics define the appearance of various widgets in a character mode application \($GUI=$CHR\). Each of these mnemonics has a default appearance.").

## Widget Properties

In character mode, only the Sort Alphabetically property is applicable.

The Frame property, and its dependent properties FrameColor and 3D Effect, are applied only if the Dynamic property is True, and the field does not have focus.

Table 1. Drop-Down List Widget Properties Property |  Physical name |  Dynamic?  
---|---|---  
[3-D Effect](3D_3DEffect.md "Indicates whether a 3D effect is applied to a frame around the widget at run time.") |  3D |  No  
[Attach to Window Border](ATTACH_AttachToWindowBorder.md "The Attach to Window Border \(Attach\) widget property attaches the widget \(or area frame\) to one or more form window borders or split bars at runtime. This allows the element to be resized or moved when the window is resized or a split bar moved.") |  Attach |  Yes  
[Background Color](BACKCOLOR_BackgroundColor.md "The Background Color \(BackColor\) property determines the color to use as the background of the object.") |  BackColor |  Yes  
[Gradient Fill Style](BackcolorFill.md "The Gradient Fill Style \(BackColorFill\) property determines whether the background color is solid, or graduated from light to dark.") |  BackColorFill |  Yes  
[Active Background Color](ColorSelect.md "The Active Background Color \(BackColorSelect\) property defines the background color of a tab, menu item, or panel button when it has been selected.") |  BackColorSelect |  Yes  
Bottom Line |  BottomLine |  Yes  
[Dimmed Background Color](DimmedBackColor_BackgroundDimming.md "Determines whether the background color of the widget is changed when the field syntax is DIM, so the field cannot get focus or be edited.") |  DimmedBackColor |  Yes  
[Draw Outside](DrawOutside.md "Draw the list outside the widget area.") |  DrawOutside |  No  
Dynamic (Not supported in grid cell) |  Dynamic |  No  
Extended UI |  ExtendedUI |  Yes  
Force Fit |  ForceFit |  Yes  
Foreground Color |  ForeColor |  Yes  
Active Foreground Color |  ForeColorSelect |  Yes  
Frame |  Frame |  Yes  
Frame Color |  FrameColor |  Yes  
Label Font |  LabelFont |  Yes  
[Mouse Pointer](Cursor.md "The Mouse Pointer \(Cursor\) widget property specifies the image to be used on mouse roll-over.") |  Cursor |  Yes  
Sort Alphabetically |  Sort |  No  
Tool Tip Text |  ToolTipText |  Yes  
Value and Representation |  |  Yes  
Visible Entries |  Entries |  Yes  
Widget Font |  Font |  Yes  
Item Image Size (Image Size) |  ImgSize |  No  
|  [AttachMargin](AttachMargin.md "Size of the margin, on all sides of the widget, when it is attached to at least one window border.") |  Yes  
|  PopupRect |  Yes   

**Related Information**  

ValRep Lists for Widgets

ValRep List Syntax