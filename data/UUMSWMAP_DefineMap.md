[📋 Table of Contents](../toc.md)

---

# Define Map Properties

Define the properties of a map widget when it appears in Microsoft Windows. 

Use the map widget to define areas of the users screen that are potentially sensitive to mouse action. To define polygons, click the >> button adjacent to the image Preview.

For more information on map widgets, see [Map](Map.md "The map widget defines areas of an image field that are potentially sensitive to mouse action.").

## Properties

Table 1. Map Widget Properties Property  |  Physical Name  |  Dynamic   
---|---|---  
[3-D Effect](3D_3DEffect.md "Indicates whether a 3D effect is applied to a frame around the widget at run time.") |  3D |  Yes   
[Attach to Window Border](ATTACH_AttachToWindowBorder.md "The Attach to Window Border \(Attach\) widget property attaches the widget \(or area frame\) to one or more form window borders or split bars at runtime. This allows the element to be resized or moved when the window is resized or a split bar moved.") |  Attach |  Yes   
[Background Color](BACKCOLOR_BackgroundColor.md "The Background Color \(BackColor\) property determines the color to use as the background of the object.") |  BackColor |  Yes   
[Disable Polygon](DISABLE_DisablePolygon.md "Indicates whether the polygon is enabled for the user to click.") |  Disable |  Yes   
[Frame](FRAME_Frame.md "Determines whether a border is displayed around the widget at run time.") |  Frame |  Yes   
[Foreground Color](FORECOLOR_ForegroundColor.md "The Foreground Color \(ForeColor\) property specifies the color to use as the foreground \(usually the text color\).") |  ForeColor |  Yes   
[Highlight](Highlight.md "Specify how the selected polygon is displayed.") |  Highlight |  Yes   
[Image Type](UIMGTYPE_ImageType.md "Type of image to use.") |  UIMGTYPE |  No  
[Image Name](Picture.md "Image to use as the background image on the map widget.") |  Picture |  No  
[Label Font](LABELFONT_LabelFont.md "Font for the label associated with this widget, and the tool tip text.") |  LabelFont |  Yes   
[Monochrome Bitmap](Monochrome_MonochromeBitmap.md "Specifies how monochrome images are displayed in the foreground and background colors of the field or parent object.") |  Monochrome |  Yes   
[Mouse Activation](MouseActivation.md "Specify the mouse action that activates the Value Changed trigger of a map widget or an object in an OLE container widget.") |  MouseActivation |  Yes   
[Pop-up Menu](PopupMenu.md "Indicates whether clicking the right mouse button on the map activates a pop-up menu that displays the polygon titles.") |  PopupMenu |  Yes   
[Preserve Aspect Ratio](PRESERVEASPECT_PreserveAspectRatio.md "The Preserve Aspect Ratio \(PreserveAspect\) whether the aspect ratio of the image is preserved at all times") |  PreserveAspect |  Yes   
[Preview](PREVIEW_MAP.md "Shows a preview of the map image.") |  |  No, used only to display image in properties form  
[Rollover Image Type](Rollover_Image_Type.md "Type of image used for the map widget's rollover image") |  |  No  
[Rollover Image Name](RollOver.md "Image to use as the rollover image on the map widget.") |  Rollover |  No  
[Sense](Sense.md "Type of visual feedback provided when the cursor moves over an enabled polygon.") |  Sense |  Yes   
[Toggle Polygon](TOGGLE_TogglePolygon.md "Indicates whether the Value Changed trigger is activated when a previously selected polygon is selected for the second time.") |  Toggle |  Yes   
[Tool Tip](ToolTip.md "The Tool Tip widget property determines whether a tool tip is displayed when the cursor hovers over the command button or an enabled polygon. This property can only be used if the field contains a glyph.") |  Tooltip |  Yes   
|  [AttachMargin](AttachMargin.md "Size of the margin, on all sides of the widget, when it is attached to at least one window border.") |  Yes  
|  [PopupRect](PopupRect.md "Defines a rectangle to use as an anchor for a popup form, in character cells or pixels.") |  Yes   
  
## How to

  * [Defining Map Widgets](Define_a_map_widget.md "Use the map widget to define areas of an image that are potentially sensitive to mouse action.")

  * [Setting Widget Properties](settingWidgetProperties.md "Widget properties can be specified in the application .ini file, in the application model, in components \(and their templates\), and in Proc and JavaScript.")