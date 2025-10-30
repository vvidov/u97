[📋 Table of Contents](../toc.md)

---

# Defining OCX Container Widgets

## Before You Begin

To use OCX support, you need the following DLLs:

  * MFC80.DLL (MFC core)

  * MSVCRT.DLL (run-time support for Visual C).

To define an OCX container widget:

  1. Set the component field's Widget Type to OcxContainer. 

  2. Select the control. Click >> next to the OCX Name field to select the OCX control to use. 

The OCX must be registered with your system. Normally, the OCX installation software handles registration of the OCX. When you select an OCX container as the widget type, you can view the OCX controls available to in the OCX Name property. Only registered OCXs are listed. 

  3. Map an OCX property to the value of the OCX field in Field Value Linked To. 

  4. To map OCX events to extended triggers, select [Use Extended Triggers](ExtendedTriggers_UseExtendedTriggers.md "Determines whether extended triggers can be fired by the widget."). Otherwise, select the OCX event for the appropriate trigger: 

     * [Fire Value Changed On](Changeevent_FireValueChangedOn.md "OCX control events that fires the Value Changed trigger.")map to the Field Value Changed trigger.

     * [Fire Detail Trigger On](Acceptevent_FireDetailTriggerOn.md "OCX control event that fires the Detail trigger.")map to the Detail trigger.

     * [Fire Async Trigger On](Asychevent_FiredAsynchTriggerOn.md "OCX control event that fires the Asynchronous Interrupt trigger.")map them to the Async trigger.

![Note icon](../images/note_icon.gif)Note: Using Extended Triggers is preferred to mapping OCX events to triggers, and much more flexible. However, there are limitations to using extended triggers for OCX events. For more information, see [Extended Triggers for OCX Container Widgets](Extended_triggers_for_OCX_container_widgets.md "An extended trigger is called by an OCX control when an OCX event takes place. The OCX container widget does not have a fixed set of extended triggers; rather, it depends on the OCX that is loaded into the container.").

  5. Click Generate Signature to create a signature of the OCX control.

The signature enables you to address the OCX methods in Proc. You can examine the signature in the Signature Editor.

  6. Optionally, click Load License to retrieve the license information from the OCX and encapsulate it into the form component.

OCX controls are often licensed. To deploy form components that use OCX controls, you need to deploy the licenses as well. Uniface supplies only a license distribution mechanism, not the licenses themselves. You must obtain the appropriate licenses for your OCX controls.

  7. Instantiate the OCX control, obtain its handle, call methods on the control, and set properties in Proc. For more information, see [Using OCX Controls in Proc](Invoke_OCX_methods_in_Proc.md "Uniface uses COM to invoke methods and properties of the OCX control in Proc. The $ocxhandle and $fieldproperties Proc functions can be used to invoke methods and set OCX properties.").

  8. Test Form Components Containing OCX Controls. For more information, see Test Form Components Containing OCX Controls.

**Subtopics**

  * [Extended Triggers for OCX Container Widgets](Extended_triggers_for_OCX_container_widgets.md)  
An extended trigger is called by an OCX control when an OCX event takes place. The OCX container widget does not have a fixed set of extended triggers; rather, it depends on the OCX that is loaded into the container.
  * [Using OCX Controls in Proc](Invoke_OCX_methods_in_Proc.md)  
Uniface uses COM to invoke methods and properties of the OCX control in Proc. The $ocxhandle and $fieldproperties Proc functions can be used to invoke methods and set OCX properties.
  * Test Form Components Containing OCX Controls  
Form components using an OCX cannot be tested within the Uniface UDE because the tested component, and therefore the OCX control, maintains the behavior of the UDE rather than your application. This means that the OCX is loaded in a type of development mode (ambient UserMode) that might have some restrictions for the OCX.

**Related Information**  

[OCX Container](OCX_container.md "An OCX container widget enables you to use Microsoft OCX controls on your form components. You can define any OCX control installed on your system and map OCX properties and OCX events to fields and triggers. You can use Proc to activate OCX methods and let the OCX control activate extended triggers.")