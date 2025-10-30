[📋 Table of Contents](../toc.md)

---

#  Map

The map widget defines areas of an image field that are potentially sensitive to mouse action. 

Characteristic |  Description  
---|---  
Logical Widget Name: |  Map   
Physical Widget Default Definition:  |  umap (font=label)   
Standard Triggers: | 

  * [Detail (Field)](Detail_field_level.md "Location for reacting to ^DETAIL structure editor function, field level.")
  * Value Changed

Extended Triggers: |  rollover  
Supported in Grid? |  No  
  
## Description

The map widget contains defined arbitrary shapes (called polygons) on the displayed image. These shapes are not visible to the user, but can be configured to provide visible feedback when the cursor moves over them. Each polygon (or group of polygons) has a tag name associated with it. 

The Value Changed trigger is activated when a user clicks an enabled polygon. The Rollover extended trigger is activated when the mouse moves over a polygon, if the Sense field has been set to rollover. The Detail trigger is activated with ^DETAIL (GOLD D or Control+D). Uniface assigns the selected polygons tag name to the map field's value where it can be used to take appropriate action in a Proc module.

## Widget Properties

Table 1. Map Widget Properties Property  |  Physical Name  |  Dynamic   
---|---|---  
[3-D Effect](3D_3DEffect.md "Indicates whether a 3D effect is applied to a frame around the widget at run time.") |  3D |  Yes   
[Attach to Window Border](ATTACH_AttachToWindowBorder.md "The Attach to Window Border \(Attach\) widget property attaches the widget \(or area frame\) to one or more form window borders or split bars at runtime. This allows the element to be resized or moved when the window is resized or a split bar moved.") |  Attach |  Yes   
[Background Color](BACKCOLOR_BackgroundColor.md "The Background Color \(BackColor\) property determines the color to use as the background of the object.") |  BackColor |  Yes   
[Disable Polygon](DISABLE_DisablePolygon.md "Indicates whether the polygon is enabled for the user to click.") |  Disable |  Yes   
[Frame](FRAME_Frame.md "Determines whether a border is displayed around the widget at run time.") |  Frame |  Yes   
[Foreground Color](FORECOLOR_ForegroundColor.md "The Foreground Color \(ForeColor\) property specifies the color to use as the foreground \(usually the text color\).") |  ForeColor |  Yes   
[Highlight](Highlight.md "Specify how the selected polygon is displayed.") |  Highlight |  Yes   
Image Type |  UIMGTYPE |  No  
Image Name |  Picture |  No  
[Label Font](LABELFONT_LabelFont.md "Font for the label associated with this widget, and the tool tip text.") |  LabelFont |  Yes   
Monochrome Bitmap |  Monochrome |  Yes   
Mouse Activation |  MouseActivation |  Yes   
Pop-up Menu |  PopupMenu |  Yes   
Preserve Aspect Ratio |  PreserveAspect |  Yes   
Preview |  |  No, used only to display image in properties form  
Rollover Image Type |  |  No  
Rollover Image Name |  Rollover |  No  
Sense |  Sense |  Yes   
Toggle Polygon |  Toggle |  Yes   
Tool Tip |  Tooltip |  Yes   
|  [AttachMargin](AttachMargin.md "Size of the margin, on all sides of the widget, when it is attached to at least one window border.") |  Yes  
|  PopupRect |  Yes   

**Related Information**  

[Defining Map Widgets](Define_a_map_widget.md "Use the map widget to define areas of an image that are potentially sensitive to mouse action.")