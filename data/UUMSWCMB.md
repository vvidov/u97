[📋 Table of Contents](../toc.md)

---

# Define Combo Box Properties

Define the properties of the combo box.

For information on combo boxes, see [Combo Box](Combo_box.md "The combo box widget that allows users to select one item from a previously defined list, or enter their own data instead.").

## Properties

Table 1. Combo Box Widget Properties Property  |  Physical name  |  Dynamic?   
---|---|---  
[3-D Effect](3D_3DEffect.md "Indicates whether a 3D effect is applied to a frame around the widget at run time.") |  3D |  No   
[Attach to Window Border](ATTACH_AttachToWindowBorder.md "The Attach to Window Border \(Attach\) widget property attaches the widget \(or area frame\) to one or more form window borders or split bars at runtime. This allows the element to be resized or moved when the window is resized or a split bar moved.") |  Attach |  Yes   
[Auto Select](AUTOSELECT_AutoSelect.md "Specify whether the text in the widget is selected when the field gets focus.") |  AutoSelect |  Yes   
[Background Color](BACKCOLOR_BackgroundColor.md "The Background Color \(BackColor\) property determines the color to use as the background of the object.") |  BackColor |  Yes  
[Dimmed Background Color](DimmedBackColor_BackgroundDimming.md "Determines whether the background color of the widget is changed when the field syntax is DIM, so the field cannot get focus or be edited.") |  DimmedBackColor |  Yes  
[Bottom Line](Underline.md "If enabled, displays the field with an underline rather than a frame border.") |  BottomLine |  Yes  
[Draw Outside](DrawOutside.md "Draw the list outside the widget area.") |  DrawOutside |  No  
[Visible Entries](ENTRIES_VisibleEntries.md "Number of entries displayed when the combo box is dropped down.") |  Entries |  Yes   
[Force Fit](FORCEFIT_ForceFit.md "Indicates whether list items are displayed no deeper than one character cell.") |  ForceFit |  No   
[Foreground Color](FORECOLOR_ForegroundColor.md "The Foreground Color \(ForeColor\) property specifies the color to use as the foreground \(usually the text color\).") |  ForeColor |  Yes  
[Frame](FRAME_Frame.md "Determines whether a border is displayed around the widget at run time.") |  Frame |  No   
[Insertion Mode](INSERT_InsertionMode.md "Specify whether the user can dynamically modify the contents of the combo box by having their typed input automatically inserted into the list of predefined items.") |  Insert |  No   
[Label Font](LABELFONT_LabelFont.md "Font for the label associated with this widget, and the tool tip text.") |  LabelFont |  Yes   
[Show Ellipsis](ShowEllipsis.md "If enabled, displays an ellipsis \(\) if there is more data than fits in a text field.") |  ShowEllipsis |  No  
[Sort Alphabetically](SORT_SortAlphabetically.md "Specify whether the items in this widget are sorted alphabetically when displayed at run time.") |  Sort |  No   
Value1 |  |   
[Widget Font](FONT_WidgetFont.md "The Widget Font \(Font\) property determines the font used to display the text in this widget.") |  Font |  Yes   
|  [AttachMargin](AttachMargin.md "Size of the margin, on all sides of the widget, when it is attached to at least one window border.") |  Yes  
[Double-Click](DBLCLK_DoubleClick.md "Determines how Uniface reacts when the user double-clicks in this widget.") |  DblClk |  Yes  
|  [PopupRect](PopupRect.md "Defines a rectangle to use as an anchor for a popup form, in character cells or pixels.") |  Yes   
  
## How to

[Setting Widget Properties](settingWidgetProperties.md "Widget properties can be specified in the application .ini file, in the application model, in components \(and their templates\), and in Proc and JavaScript.")

____________________

1|  This entry is not mapped to a widget property, but is handled in the same way as a ValRep list.  
---|---