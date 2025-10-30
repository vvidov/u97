[📋 Table of Contents](../toc.md)

---

# OLE Container

The OLE container widget allows you to embed or define links to OLE objects in your Uniface applications. 

Characteristic |  Description  
---|---  
Logical Widget Name: |  OleContainer   
Physical Widget Default Definition:  |  uolecontainer  
Standard Triggers: | 

  * [Detail (Field)](Detail_field_level.md "Location for reacting to ^DETAIL structure editor function, field level.")
  * Value Changed

Extended Triggers: |  None  
Supported in Grid? |  No  
  
## Description

The Object Linking and Embedding (OLE) Container widget allows you to embed or define links to OLE objects in your Uniface applications. The OLE container widget can contain only one embedded or linked OLE object, although you can have more than one container widget on a form. This widget allows you to integrate OLE objects (for example, bitmap images, .wav files, Microsoft Excel spreadsheets, and so on) into Uniface applications. 

This widget is available only for Microsoft Windows 2000 and higher. 

The UOLEINSERTOBJECT function allows you to access the OLE pointer held in Uniface. This function must be exported as follows: 

     XEXPORT (void) UOLEINSERTOBJECT (void)

If the user focuses on the OLE container, by pressing either GOLD D or Control+D, the Detail trigger is activated. 

## Widget Properties

Table 1. OLE Container Widget Properties Property  |  Physical name  |  Dynamic   
---|---|---  
[3-D Effect](3D_3DEffect.md "Indicates whether a 3D effect is applied to a frame around the widget at run time.") |  3D |  Yes   
[Allowed Classes](Allowedclasses.md "Comma-separated list of object classes that can be held in the OLE container widget.") |  AllowedClass |  No   
[Allow Embedded Object](AllowEmbedding_AllowEmbeddedObject.md "Indicates whether the widget can contain an embedded object.") |  AllowEmbedding |  Yes   
[Allow Linked Object](AllowLink_AllowLinkedObject.md "Specify whether the widget can be linked to an object.") |  AllowLink |  Yes   
[Attach to Window Border](ATTACH_AttachToWindowBorder.md "The Attach to Window Border \(Attach\) widget property attaches the widget \(or area frame\) to one or more form window borders or split bars at runtime. This allows the element to be resized or moved when the window is resized or a split bar moved.") |  Attach |  Yes   
[Background Color](BACKCOLOR_BackgroundColor.md "The Background Color \(BackColor\) property determines the color to use as the background of the object.") |  BackColor |  Yes   
[Display as Icon](DisplayAsIcon.md "Indicates whether the widget displays an icon or the data itself.") |  DisplayAsIcon |  Yes   
[NotifyOnChange](NotifyOnChange.md "Indicate whether to fire the Value Changed trigger when linked data in the OLE contrainer is changed.") |  NotifyOnChange |    
[Frame](FRAME_Frame.md "Determines whether a border is displayed around the widget at run time.") |  Frame |  Yes   
[Label Font](LABELFONT_LabelFont.md "Font for the label associated with this widget, and the tool tip text.") |  LabelFont |  Yes   
[Mouse Activation](MouseActivation.md "Specify the mouse action that activates the Value Changed trigger of a map widget or an object in an OLE container widget.") |  MouseActivation |  Yes   
|  [AttachMargin](AttachMargin.md "Size of the margin, on all sides of the widget, when it is attached to at least one window border.") |  Yes  
|  PopupRect |  Yes