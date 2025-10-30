[📋 Table of Contents](../toc.md)

---

# Picture

The picture widget displays an image. 

Characteristic |  Description  
---|---  
Logical Widget Name: |  Picture  
Physical Widget Default Definition:  |  upicture  
Standard Triggers: |  [Detail (Field)](Detail_field_level.md "Location for reacting to ^DETAIL structure editor function, field level.")activated by double-clicking while the field has focus. Value Changedactivated if the value of the field changes as a result of a paste operation, the ^INS_FILE function, or anything else that empties the field.  In Microsoft Windows, also:

  * [Field Gets Focus](FieldGetsFocus.md "For handling the processing that should happen when a field gets focus; usually used for user interface actions such as prompting the user with a hint message, or modifying the way a field is displayed.")
  * [Help (Field)](Help2.md "Location for reacting to user's request for online help, field level.")
  * [Leave Field](LeaveField.md "Trigger that defines what happens after a user successfully leaves a field \(that is, after all data validation checks have completed without error\); a negative return value prevents the user leaving the field.")

Extended Triggers: | 

  * [copyto](copyto.md "The extended trigger copyto is fired when a drop with drop action Copy occurs.")
  * [createshortcutto](createshortcutto.md "The extended trigger createshortcutto is fired when a drop with drop action Create Shortcut occurs.")
  * [movefrom](movefrom.md "The extended trigger movefrom is fired on the drag source when a drop with drop action Move occurs.")
  * [moveto](moveto.md "The extended trigger moveto is fired on the drag source when a drop with drop action Move occurs.")
  * [movewithin](movewithin.md "The extended trigger moveWithin is fired on the drag source when a drop with drop action Move occurs, if the drag & drop occurs within the same widget.")

Supported in Grid?: |  Yes  
  
## Description

A picture widget represents the contents of the underlying field as a picture. The Value property of an picture widget can specify an image on disk, a glyph in UOBJ, or image data from the database (sometimes known as Binary Large OBjects, or BLOBs). 

Picture fields are normally used for display purposes only. They do not support facilities for editing the image in the field. Some structure editor functions can be used to dump to or load from file and to cut, copy, or paste via the native GUI clipboard. 

This widget is not supported in character mode. It is mapped to a text field. 

## Drag and Drop Behavior

Picture widgets also support drag and drop behavior. For example, it is possible to drag and image from a picture into a tree widget, or vice versa, or from one picture widget to another. When an image object is dragged over the target, Uniface determines which drag-and-drop format to use, and the appropriate cursor. 

To program such drag-and-drop behavior, you need to define drag-and-drop formats and edit the extended triggers for the behavior you want.

When a drop action takes place, the relevant extended triggers are fired, once for each selected object. If the Proc in an extended trigger returns -1, the associated object is not dropped. If Proc returns -2, dropping of all objects is aborted. 

## Widget Properties

Table 1. Picture Widget Properties Property |  Physical name |  Dynamic  
---|---|---  
[3-D Effect](3D_3DEffect.md "Indicates whether a 3D effect is applied to a frame around the widget at run time.") |  3D |  Yes  
[AllowVerticalExpansion](Allow_Vertical_Expansion.md "Allows the a picture widget to be vertically expanded when it is printed") |  AllowVerticalExpansion |  Yes  
[Attach to Window Border](ATTACH_AttachToWindowBorder.md "The Attach to Window Border \(Attach\) widget property attaches the widget \(or area frame\) to one or more form window borders or split bars at runtime. This allows the element to be resized or moved when the window is resized or a split bar moved.") |  Attach |  Yes  
[Background Color](BACKCOLOR_BackgroundColor.md "The Background Color \(BackColor\) property determines the color to use as the background of the object.") |  BackColor |  Yes  
[Foreground Color](FORECOLOR_ForegroundColor.md "The Foreground Color \(ForeColor\) property specifies the color to use as the foreground \(usually the text color\).") |  ForeColor |  Yes  
[Frame](Frame_Picture.md "Determines whether a border is displayed around the Picture widget at run time.") |  Frame |  Yes  
[Horizontal Alignment](HALIGN_HorizontalAlignment.md "The Horizontal Alignment \(Halign\) property determines the how the text or image is aligned in the widget, entity, or window.") |  Halign |  Yes  
[Horizontal Scaling](HSCALE_HorizontalScaling.md "The Horizontal Scaling \(Hscale\) property determines how the image is horizontally scaled; valid only for Image data types.") |  Hscale |  Yes  
[Horizontal Scroll Bar](HSCROLL_HorizontalScrollBar.md "Determines whether a horizontal scroll bar is displayed for this widget.") |  Hscroll |  Yes  
[Hover View](HoverView.md "Display the contents of a field in a tool tip when the cursor is positioned over the field.") |  HoverView |  Yes  
[Label Font](LABELFONT_LabelFont.md "Font for the label associated with this widget, and the tool tip text.") |  LabelFont |  Yes  
[Monochrome Bitmap](Monochrome_MonochromeBitmap.md "Specifies how monochrome images are displayed in the foreground and background colors of the field or parent object.") |  Monochrome |  Yes  
[Mouse Pointer](Cursor.md "The Mouse Pointer \(Cursor\) widget property specifies the image to be used on mouse roll-over.") |  Cursor |  Yes  
Preserve Aspect Ratio |  PreserveAspect |  Yes  
Switch Palette |  SwitchPalette |  Yes  
Tool Tip Text |  ToolTipText |  Yes  
Transparency |  Transparency |  Yes  
Value and Representation |  |  Yes  
Vertical Alignment |  Valign |  Yes  
Vertical Scaling |  Vscale |  Yes  
Vertical Scroll Bar |  Vscroll |  Yes  
|  [AttachMargin](AttachMargin.md "Size of the margin, on all sides of the widget, when it is attached to at least one window border.") |  Yes  
|  PopupRect |  Yes   
Drag-and-Drop Formats   
[Accepted Drop Formats](DropFormat.md "Specifies the drag-and-drop formats that can be used to use when dropping objects in this widget") |  DropFormat |  Yes  
[Supported Drag Formats](DragFormat.md "Specifies the drag-and-drop formats that can be used to use when dragging objects in this widget.") |  DragFormat |  Yes  
[Use Field Actions for All Drop Formats](DropActions.md "Specifies the text displayed in the pop-up menu for allowed actions when dropping objects in this widget.") |  DropActions |  Yes  

**Related Information**  

[Image Handling](ImageHandling.md "Uniface can display and print pictures that are stored as image files on disk, as glyphs, or BLOBs in a database. The type of picture can affect performance.")

[Defining Drag and Drop Behavior for Picture and Tree Widgets](Define_Drag_Drop_properties.md "Drag and drop properties are supported by picture widgets and items in the tree widget.")

[Drag and Drop Behavior](Drag_Drop.md "Drag and drop behavior enables the user to select an object and drag it to another location with the mouse. When the mouse button is released, the selected object is copied, moved, or linked to by a shortcut.")