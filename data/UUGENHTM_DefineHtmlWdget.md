[📋 Table of Contents](../toc.md)

---

# Define HTML Widget Properties

For more information, see [HTML Widget](HtmlWidget.md "The HTML widget renders HTML code \(including HTML, CSS, and JavaScript\) or a web page \(when the field value is a URL prefixed by an ampersand \(&).").

## Fields

Table 1. HTML Widget Properties  Property  |  Physical Name |  Dynamic?  
---|---|---  
[3-D Effect](3D_3DEffect.md "Indicates whether a 3D effect is applied to a frame around the widget at run time.") |  3D |  Yes  
[Frame](FRAME_Frame.md "Determines whether a border is displayed around the widget at run time.") |  Frame |  Yes  
[Use Extended Triggers](ExtendedTriggers_UseExtendedTriggers.md "Determines whether extended triggers can be fired by the widget.") |  ExtendedTriggers |  Yes   
[Enable JavaScript](EnableJavaScript.md "Specify whether JavaScript is allowed to be executed in the widget.") |  EnableJavaSCript |  No  
[Use Field Value](UseFieldValue.md "Determine whether the widget uses the field value to render the content in the widget, or whether the contents can be changed in Proc without affecting the value.") |  UseFieldValue |  Yes   
[Attach to Window Border](ATTACH_AttachToWindowBorder.md "The Attach to Window Border \(Attach\) widget property attaches the widget \(or area frame\) to one or more form window borders or split bars at runtime. This allows the element to be resized or moved when the window is resized or a split bar moved.") |  Attach |  Yes  
[Base URL](BaseURL.md "Specify the base URL used to find the related resources of the HTML widget.") |  BaseURL |  Yes  
[Label Font](LABELFONT_LabelFont.md "Font for the label associated with this widget, and the tool tip text.") |  LabelFont |  Yes  
|  [AttachMargin](AttachMargin.md "Size of the margin, on all sides of the widget, when it is attached to at least one window border.") |  Yes  
|  [GFPRendering](GFPRendering.md "Use this property to control whether the web page content is rendered in the Paint Tableau.") |  No  
|  [PopupRect](PopupRect.md "Defines a rectangle to use as an anchor for a popup form, in character cells or pixels.") |  Yes   
|  [UnifaceKeys](UnifaceKeys_UnifaceProcessedKeys.md "Comma-separated list of keys and key combinations to be handled by Uniface rather than the HTML or OCX.") |  Yes   
  
## How to

  * [Setting Widget Properties](settingWidgetProperties.md "Widget properties can be specified in the application .ini file, in the application model, in components \(and their templates\), and in Proc and JavaScript.")