[📋 Table of Contents](../toc.md)

---

# Drag-and-Drop

The drag-and-drop widget enables the user to transfer values or perform other actions by dragging an object from one widget and dropping it on another. 

Characteristic |  Description  
---|---  
Logical Widget Name: |  DragSource and DropTarget   
Physical Widget Default Definition:  |  udragdrop DragSource: udragdrop(source=on;label=on;sourcefeedback=icon) DropTarget: udragdrop(target=on;label=on;targetfeedback=copy,move;targethilite=halftone)  
Standard Triggers: | 

  * [Detail (Field)](Detail_field_level.md "Location for reacting to ^DETAIL structure editor function, field level.")
  * Value Changed

Extended Triggers: |  None  
Supported in Grid? |  No  
  
## Description

The drag-and-drop widget allows you to transfer values between udragdrop widgets using a drag-and-drop metaphor. It also accepts drops from other Uniface applications and from Microsoft Windows Explorer. The Value Changed and Detail triggers can be used to achieve more complicated behavior than just the transfer of values. 

![Note icon](../images/note_icon.gif)Note: If Uniface (idf.exe or uniface.exe) is run as administrator, it may not possible to drag and drop from Windows Explorer to Uniface. This is because different security policies are applied in the source and target applications.

In character mode, this widget is mapped to an edit box. 

![Note icon](../images/note_icon.gif)Note: Unlike the Tree and Picture widgets, which also support drag and drop behavior, the Drag-and-Drop widget does not use drag and drop formats.

## Source and Target

A drag-and-drop widget can be set to be a source, a target, or both. However, an object cannot be dragged from a widget to the same widget, that is, releasing an object over its own source does not cause a drop event.

If Source is set to TRUE, the user can click the left mouse button on the widget and drag the contents onto another widget acting as a drag target. When dragging starts, the Detail trigger is fired with [$result](result.md "Return the result of certain Proc statements and tree widget events.") set to StartDrag. During dragging, the mouse pointer can have a variety of shapes, including a _no entry_ sign when the pointer is not over a valid target. 

If Target is set to TRUE, the user can drag an object from another udragdrop widget onto it. When the mouse pointer is over the target and if the object being dragged matches an entry in the targets ValRep definition, the mouse pointer changes from the _no entry_ sign to something more appropriate. When the user releases the mouse button (and the object is acceptable) the contents of the source are copied to the target. The target then fires its Value Changed trigger. 

For targets that accept both copies and moves, $result should be inspected to determine the type of operation selected by the user. 

When a drop target represents an action (for example, print, delete) rather than a container (for example, a directory or field list), it usually sets up its ValRep differently.

Objects can be dragged between different Uniface applications as long as the targets accept the objects held by the sources. 

One or more files can be dragged from the Microsoft Windows File Manager or Explorer to a drop target that includes file (or the wildcard) in its ValRep. The object that is dropped has file in the first subfield, and all selected file names (fully qualified) in the following subfields.

You cannot start dragging by grabbing the label. Instead, you must grab the icon.

## Triggers

Use the Value Changed trigger for Proc code that handles drop events in a drop target. When this trigger is fired, the field contains the object that was dropped on to it (including all subfields). Usually the first subfield would be inspected to determine the class of the object, any other subfields could be used to identify the instance (for example, a primary key). 

The Detail trigger in the drag source can contain Proc code that: 

  * Prepares for a drag-and-drop operation. It is fired when dragging starts, with $result set to StartDrag. A possible use for this would be to collect key fields of an occurrence. 

  * Handles double-clicks on both source and target. In this situation, $result is set to DoubleClick to differentiate it from a StartDrag. (A drag operation does not start with a click, it only starts after the mouse has actually been moved.) 

## Subfields

Only the first subfield of the contents is used to match with the ValRep definition. Other subfields may be used to add data that is dragged and dropped together with the first subfield. This means that the first subfield identifies the type of object held by the widget, and the other subfields are the instance variables (or primary key) of the object.

To displayed the second subfield in the label associated with the widget, set the Label property. In this way, the icon reflects the type of object and the label identifies the instance. To start dragging, the user must click the icon, not the label.

Use a wildcard definition (single GOLD *) in the ValRep list to display any value that is not specified elsewhere in the ValRep definition.

## Widget Properties

Table 1. Drag-and-Drop Widget Properties Property |  Physical name |  Dynamic  
---|---|---  
[3-D Effect](3D_3DEffect.md "Indicates whether a 3D effect is applied to a frame around the widget at run time.") |  3D |  Yes  
[Attach to Window Border](ATTACH_AttachToWindowBorder.md "The Attach to Window Border \(Attach\) widget property attaches the widget \(or area frame\) to one or more form window borders or split bars at runtime. This allows the element to be resized or moved when the window is resized or a split bar moved.") |  Attach |  Yes  
[Background Color](BACKCOLOR_BackgroundColor.md "The Background Color \(BackColor\) property determines the color to use as the background of the object.") |  Backcolor |  Yes  
[Bitmap](BITMAP_NAME.md "Name of the bitmap if Source Feedback is set to Bitmap.") |  Bitmap |  Yes  
Dynamic Label |  Label |  Yes  
Frame |  Frame |  Yes  
Image Size |  ImgSize |  No  
Item Image Alignment(Label Image Alignment) |  ImageLabelAlign |  Yes  
Label Font |  LabelFont |  Yes  
Parent Draw |  ParentDraw |  Yes  
Source |  Source |  Yes  
Source Feedback |  SourceFeedBack |  Yes  
Target |  Target |  Yes  
Target Feedback |  TargetFeedBack |  Yes  
Target Highlight |  TargetHiLite |  Yes  
Value and Representation |  |  Yes  
|  [AttachMargin](AttachMargin.md "Size of the margin, on all sides of the widget, when it is attached to at least one window border.") |  Yes  
|  PopupRect |  Yes   

**Related Information**  

Drag and Drop Behavior

ValRep Lists for Widgets