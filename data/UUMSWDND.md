[📋 Table of Contents](../toc.md)

---

# Define Drag and Drop Properties

Define the widget properties for a drag source or drag target widget.

For information on drag and drop widgets, see [Drag-and-Drop](Drag_and_drop.md "The drag-and-drop widget enables the user to transfer values or perform other actions by dragging an object from one widget and dropping it on another."). 

## Properties

Table 1. Drag-and-Drop Widget Properties Property |  Physical name |  Dynamic  
---|---|---  
[3-D Effect](3D_3DEffect.md "Indicates whether a 3D effect is applied to a frame around the widget at run time.") |  3D |  Yes  
[Attach to Window Border](ATTACH_AttachToWindowBorder.md "The Attach to Window Border \(Attach\) widget property attaches the widget \(or area frame\) to one or more form window borders or split bars at runtime. This allows the element to be resized or moved when the window is resized or a split bar moved.") |  Attach |  Yes  
[Background Color](BACKCOLOR_BackgroundColor.md "The Background Color \(BackColor\) property determines the color to use as the background of the object.") |  Backcolor |  Yes  
[Bitmap](BITMAP_NAME.md "Name of the bitmap if Source Feedback is set to Bitmap.") |  Bitmap |  Yes  
[Dynamic Label](LABEL_DynamicLabel.md "Indicates whether the associated label for the widget's field is updated dynamically to reflect the object contained in the widget.") |  Label |  Yes  
[Frame](FRAME_Frame.md "Determines whether a border is displayed around the widget at run time.") |  Frame |  Yes  
[Image Size](menuImgSize.md "Defines the size used to display an image in widgets and menu items, when both an image and text are defined for the value.") |  ImgSize |  No  
Item Image Alignment([Label Image Alignment](ImageLabelAlign.md "The Label Image Alignment property defines the position of the image relative to the label text, when the tab or button label specifies both an image and a text..")) |  ImageLabelAlign |  Yes  
[Label Font](LABELFONT_LabelFont.md "Font for the label associated with this widget, and the tool tip text.") |  LabelFont |  Yes  
[Parent Draw](ParentDraw.md "Defines whether the widget is transparent") |  ParentDraw |  Yes  
[Source](Source.md "Indicates whether the widget acts as a drag-and-drop source.") |  Source |  Yes  
[Source Feedback](SourceFeedback.md "Controls the feedback the user receives during drag-and-drop operations.") |  SourceFeedBack |  Yes  
[Target](Target.md "Specify whether the widget acts as a drag-and-drop target.") |  Target |  Yes  
[Target Feedback](TargetFeedback.md "Action performed by dropping on object on this target.") |  TargetFeedBack |  Yes  
[Target Highlight](TARGETHILITE_TargetHighlight.md "Type of highlighting used for the target widget when a valid object is dragged over it.") |  TargetHiLite |  Yes  
Value and Representation |  |  Yes  
|  [AttachMargin](AttachMargin.md "Size of the margin, on all sides of the widget, when it is attached to at least one window border.") |  Yes  
|  [PopupRect](PopupRect.md "Defines a rectangle to use as an anchor for a popup form, in character cells or pixels.") |  Yes   
  
## How to

[Setting Widget Properties](settingWidgetProperties.md "Widget properties can be specified in the application .ini file, in the application model, in components \(and their templates\), and in Proc and JavaScript.")

**Related Information**  

[Drag and Drop Behavior](Drag_Drop.md "Drag and drop behavior enables the user to select an object and drag it to another location with the mouse. When the mouse button is released, the selected object is copied, moved, or linked to by a shortcut.")