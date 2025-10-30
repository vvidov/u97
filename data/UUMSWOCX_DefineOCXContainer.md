[📋 Table of Contents](../toc.md)

---

# Define OCX Properties

Define the OCX control to use as a widget in your Uniface applications.

There are many OCX controls available from third parties or the public domain. 

For information on the properties, events and methods the OCX supports, refer to your OCXs documentation. For more information the OCX container widget, see [OCX Container](OCX_container.md "An OCX container widget enables you to use Microsoft OCX controls on your form components. You can define any OCX control installed on your system and map OCX properties and OCX events to fields and triggers. You can use Proc to activate OCX methods and let the OCX control activate extended triggers.").

## Buttons

  * Generate Signatureenable the calling of OCXs methods in Proc. 

  * Load Licenseload the license information of the OCX and encapsulate it in the form component. 

  * Nativeset the OCXs native controls. 

## Properties

Table 1. OCX Container Widget Properties Property |  Physical name |  Dynamic  
---|---|---  
[3-D Effect](3D_3DEffect.md "Indicates whether a 3D effect is applied to a frame around the widget at run time.") |  3D |  No  
[Attach to Window Border](ATTACH_AttachToWindowBorder.md "The Attach to Window Border \(Attach\) widget property attaches the widget \(or area frame\) to one or more form window borders or split bars at runtime. This allows the element to be resized or moved when the window is resized or a split bar moved.") |  Attach |  Yes  
[Background Color](BACKCOLOR_BackgroundColor.md "The Background Color \(BackColor\) property determines the color to use as the background of the object.") |  Backcolor |  Yes  
[Foreground Color](FORECOLOR_ForegroundColor.md "The Foreground Color \(ForeColor\) property specifies the color to use as the foreground \(usually the text color\).") |  Forecolor |  Yes  
Field Value Linked To |  ValueProp |  No   
[Fire Detail Trigger On](Acceptevent_FireDetailTriggerOn.md "OCX control event that fires the Detail trigger.") |  AcceptEvent |  Yes  
[Fire Async Trigger On](Asychevent_FiredAsynchTriggerOn.md "OCX control event that fires the Asynchronous Interrupt trigger.") |  AsyncEvent |  No  
[Fire Value Changed On](Changeevent_FireValueChangedOn.md "OCX control events that fires the Value Changed trigger.") |  ChangeEvent |  Yes  
[Frame](FRAME_Frame.md "Determines whether a border is displayed around the widget at run time.") |  Frame |  No  
[Label Font](LABELFONT_LabelFont.md "Font for the label associated with this widget, and the tool tip text.") |  LabelFont |  No  
[Preview](PREVIEW_OCX.md "Preview the actions to be performed by the OCX control. Resize the form to enlarge the view.") |  |  No, display only in properties dialog box   
|  [AttachMargin](AttachMargin.md "Size of the margin, on all sides of the widget, when it is attached to at least one window border.") |  Yes  
|  [CreateVisible](CreateVisible.md "Make data-bound OCX control visible.") |  Yes  
|  [GrabFocus](GrabFocus.md "Determines whether the OCX control first requires focus from Uniface before firing triggers.") |  Yes  
|  [TakeFocus](TakeFocus.md "Correctly sets focus to the OCX control, without requiring the user to first click on the control.") |  Yes  
|  WantTab |  No  
|  [PopupRect](PopupRect.md "Defines a rectangle to use as an anchor for a popup form, in character cells or pixels.") |  Yes   
  
Table 2. OCX Container Native PropertiesProperty | Physical Name | Dynamic?  
---|---|---  
[OCX Name](Ocx_OCXName.md "Name \(ProgID\) of the OCX control to use as a widget") | Ocx | No  
[OCX License](OcxRtLic_OCXLicense.md "Run time license for the OCX control") | OcxRtLic |    
[Set Native Properties](SetOcxNativeProp_SetNativeProperties.md "Indicates whether native OCX properties can be modified in Proc using $fieldproperties.") | SetOcxNativeProp | No  
[UnifaceKeys](UnifaceKeys_UnifaceProcessedKeys.md "Comma-separated list of keys and key combinations to be handled by Uniface rather than the HTML or OCX.") | UnifaceKeys | Yes  
[Use Extended Triggers](ExtendedTriggers_UseExtendedTriggers.md "Determines whether extended triggers can be fired by the widget.") | ExtendedTriggers | No  
  
## How to

  * [Defining OCX Container Widgets](REQUIREMENTS_FOR_OCX.md)

  * [Using OCX Controls in Proc](Invoke_OCX_methods_in_Proc.md "Uniface uses COM to invoke methods and properties of the OCX control in Proc. The $ocxhandle and $fieldproperties Proc functions can be used to invoke methods and set OCX properties.")