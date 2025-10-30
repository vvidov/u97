[📋 Table of Contents](../toc.md)

---

# Standard Triggers

Standard triggers are locations for Proc code that is executed in response to events. 

You can program the application's reaction to an event by writing Proc code in the standard trigger associated with the event. The name of the trigger describes the event or structure editor function that activates the trigger. For example, the FieldGetsFocus trigger is activated when the user clicks in a field and gives it focus. 

## Object-Related Triggers

Triggers are available at several event levels, which usually correspond to specific type of objects. For example, the ApplicationExecute trigger is an application-level trigger usually defined in the startup shell. 

Table 1. Objects and TriggersObject | Typical Triggers | Comments  
---|---|---  
Startup shells | ApplicationExecute, AsynchronousInterrupt | Application-level triggers define actions that occur during the lifetime of the application.  
Components | Execute, Accept, Quit, FormGetsFocus, Retrieve, and Store | Component-level triggers define actions scuh as Accept and Quit, which typically handle processing when the component is left in a positive or negative manner.  ![Note icon](../images/note_icon.gif)Note: The Execute, Accept, and Quit triggers are also available as public operations which are always declared as interfaces in a component signature. This ensures that both Uniface and other components can invoke these actions.  
Entities | Delete, LeaveModifiedKey, OnError, RemoveOccurrence, LeaveOccurrence, ValidateKey, ValidateOccurrence  | Entity-level triggers define the actions such as adding and removing occurrences.   
Fields | Detail, FieldGetsFocus, Format, LeaveModifiedField, ValidateField | Field-level triggers define the actions to be taken at the field level.   
Headers, trailers, break frames | FrameGetsFocus  | Page formatting triggers define how forms and reports are printed.   
  
**Subtopics**

  * Trigger Name Abbreviations  
Each trigger has a shortened name that is used when space requires. These appear in compiled Proc listings and the Uniface Debugger. The abbreviated name for a trigger is used for presenting the location of the next statement. 
  * [Triggers for Pre- and Postprocessing](triggersForPreprocessing.md)  
Some events have a distinct beginning and a distinct end, with a matching reaction to each part. Triggers for preprocessing and postprocessing determine the application behavior before and after these events.
  * [Triggers for Processing User Events](triggersForEnduserEventProcessing.md)  
An application user can activate triggers by pressing a key or choosing a menu option, or using GOLD keys to activate a structure editor function such as ^RETRIEVE, ^ACCEPT, or ^STORE . If the context is appropriate, the related trigger is activated.
  * [Triggers for Cascading Processing](triggersForCascadingProcessing.md)  
Triggers for cascading processing are entity and field-level triggers that act as called subroutines when something happens on a higher level.
  * [Triggers for Special Purposes](triggersForSpecialPurposeProcessing.md)  
There are also specialized triggers for data validation and printing.

**Related Information**  

Trigger Activation

[Triggers: Standard](Triggers_IS.md "Standard triggers are containers for Proc code that is executed when the event associated with the trigger occurs.")

[Trigger Inheritance](TriggerInheritance.md "Entity-level triggers and field-level triggers can be defined in the application model definitions for the entity or field. Modeled component entities and fields automatically inherit the triggers. If the model definitions are changed, the new definitions are recognized when the component is recompiled.")