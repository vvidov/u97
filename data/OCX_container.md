[📋 Table of Contents](../toc.md)

---

# OCX Container

An OCX container widget enables you to use Microsoft OCX controls on your form components. You can define any OCX control installed on your system and map OCX properties and OCX events to fields and triggers. You can use Proc to activate OCX methods and let the OCX control activate extended triggers.

Characteristic |  Description  
---|---  
Logical Widget Name: |  OcxContainer   
Physical Widget Default Definition:  |  uocxcontainer  
Standard Triggers: | 

  * [Detail (Entity)](Detail_entity_level.md "Location for reacting to ^DETAIL structure editor function, entity level.")
  * Value Changed

Extended Triggers: |  Varies; depends on OCX. For more information, see [Extended Triggers for OCX Container Widgets](Extended_triggers_for_OCX_container_widgets.md "An extended trigger is called by an OCX control when an OCX event takes place. The OCX container widget does not have a fixed set of extended triggers; rather, it depends on the OCX that is loaded into the container.").  
Supported in Grid? |  No  
  
## Description

An OCX control is a COM component with a visual representation. Almost every standard Windows application has a COM component that is also available as an OCX control. These OCX controls can be used in Uniface using the COM interface and the OCX container widget.

The OCX container widget enables you to: 

  * Map Open Widget Interface (OWI) properties to OCX properties 

  * Map OCX events to Uniface triggers 

  * Enable call-out to OCX methods 

## Limitations

  * The OCX Container widget does not support windowless activation of the OCX control, so all OCX controls are handled as windowed controls. 

  * The OCX container widget is always displayed as LTR (Left to Right), regardless of the environment and the field layout Direction (RTL) property.

  * OCX controls must support the Data Execution Protection (DEP) policy. Ensure that you are using the most recent version of the control. For more information, see [Data Execution Protection](applicationIntegration_009CD5B3F776C189066DCE14445019CD.html#concept_009CD5B3F776C189066DCE14445019CD__section_6726AF0688D24D2A8F6DD9404DEBA08A).

## Registration and Licenses

The OCX must be registered with your system. Normally, the OCX installation software handles registration of the OCX. When you select an OCX container as the widget type, you can view the OCX controls available to in the OCX Name property. Only registered OCXs are listed. 

OCX controls are often licensed. To deploy form components that use OCX controls, you need to deploy the licenses as well. Uniface supplies a mechanism to retrieve the license information from the OCX and encapsulates it into the form component, so it will be available in all circumstances.

![Note icon](../images/note_icon.gif)Note: Uniface supplies only a license distribution mechanism, not the licenses themselves. You must obtain the appropriate licenses for your OCX controls.

## OCX Signatures

Uniface needs the signatures of the OCX control to activate its methods (COM call-out). One OCX control can result in multiple signatures. You can generate the signatures or define them manually.

The signatures are stored in the repository in the COM subsystem and overwrite any signature having the same name. After generation, the signatures are automatically compiled and available. 

For each OCX method, Uniface generates one operation that contains as many parameters as there are OCX parameters, including all the optional OCX parameters. If you use such an operation as is, you must supply all the parameters that the method expects, otherwise the OCX control might not work correctly. If you do not want to supply some of the optional OCX parameters, use the Signature Editor to create new operations with only those parameters you want to use.

## Mapping OCX Properties and Events to Fields and Triggers

The OCX container widget does not have a fixed set of extended triggers; rather, it depends on the OCX that is loaded into the container. If the Use Extended Triggers widget property is selected, for every OCX event an extended trigger with the same name is generated in the Extended Triggers trigger of the field. 

One OCX property can be mapped to the field value. Changing the field value in Proc will automatically set the OCX property and the other way around. The properties of the OCX control are provided in its signature. 

OCX events can be mapped to triggers that will be fired if the OCX event is fired, or to extended triggers. If enabled, for every OCX event an extended trigger with the same name is generated in the Extended Triggers trigger of the field. 

The Extended Triggers trigger contains default trigger definitions. The default Proc code does nothing, but contains placeholders where you can enter Proc code.

![Note icon](../images/note_icon.gif)Note: Using Extended Triggers is preferred to mapping OCX events to triggers, and much more flexible. However, there are limitations to using extended triggers for OCX events. For more information, see [Extended Triggers for OCX Container Widgets](Extended_triggers_for_OCX_container_widgets.md "An extended trigger is called by an OCX control when an OCX event takes place. The OCX container widget does not have a fixed set of extended triggers; rather, it depends on the OCX that is loaded into the container.")..

For information about the properties and events of the OCX control, refer to the technical documentation of the OCX control.

## Instantiation and Call-out

The OCX object is instantiated after the form on which it is drawn is instantiated and executes a show, edit or display statement. The handle to the OCX object is then available and can be retrieved in Proc using the function $ocxhandle. If a signature is generated for the OCX control, it can be accessed from 4GL using its handle. (Previously this could be done only by using the perform Proc statement. )

You can use this handle to activate the public methods of the OCX control. The handle to the OCX control is destroyed if the instance of the form in which it lives is deleted. Typically, the handle of an OCX control is assigned to a component variable, which has the same scope as the OCX handle. 

For example:

     ;Execute trigger
    ;$myOcxHandle$ is component variable of type public handle
    
    show
    $myOcxHandle$ = $ocxhandle ("OCXFIELD")
    $myOcxHandle$->autostart("true")
    edit

## Testing

When the form containing the OCX is run using File ► Test in the Development Environment, the OCX control runs in the UDE rather than in your application. This means that the OCX is loaded in a type of development mode (AmbientUserMode=false) that might have some restrictions for the OCX. For more information, see Test Form Components Containing OCX Controls.

## Widget Properties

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
Preview |  |  No, display only in properties dialog box   
|  [AttachMargin](AttachMargin.md "Size of the margin, on all sides of the widget, when it is attached to at least one window border.") |  Yes  
|  [CreateVisible](CreateVisible.md "Make data-bound OCX control visible.") |  Yes  
|  [GrabFocus](GrabFocus.md "Determines whether the OCX control first requires focus from Uniface before firing triggers.") |  Yes  
|  TakeFocus |  Yes  
|  WantTab |  No  
|  PopupRect |  Yes   
  
The OCXs native properties can be retrieved from, and reapplied to the OCX using $properties. However, these properties cannot be edited. The frequency with which the OCX native properties are reapplied is controlled by the setting specified for the Set Native Properties property. 

Table 2. OCX Container Native PropertiesProperty | Physical Name | Dynamic?  
---|---|---  
OCX Name | Ocx | No  
[OCX License](OcxRtLic_OCXLicense.md "Run time license for the OCX control") | OcxRtLic |    
Set Native Properties | SetOcxNativeProp | No  
UnifaceKeys | UnifaceKeys | Yes  
[Use Extended Triggers](ExtendedTriggers_UseExtendedTriggers.md "Determines whether extended triggers can be fired by the widget.") | ExtendedTriggers | No  

**Related Information**  

[Extended Triggers for OCX Container Widgets](Extended_triggers_for_OCX_container_widgets.md "An extended trigger is called by an OCX control when an OCX event takes place. The OCX container widget does not have a fixed set of extended triggers; rather, it depends on the OCX that is loaded into the container.")

Defining OCX Container Widgets

[Using OCX Controls in Proc](Invoke_OCX_methods_in_Proc.md "Uniface uses COM to invoke methods and properties of the OCX control in Proc. The $ocxhandle and $fieldproperties Proc functions can be used to invoke methods and set OCX properties.")

[Call-Out to COM](Call_out_to_COM.md "Using the COM connector, Uniface can call out to COM objects.")