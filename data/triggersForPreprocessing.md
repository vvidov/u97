[📋 Table of Contents](../toc.md)

---

# Triggers for Pre- and Postprocessing

Some events have a distinct beginning and a distinct end, with a matching reaction to each part. Triggers for preprocessing and postprocessing determine the application behavior before and after these events.

Triggers for preprocessing determine what happens when something new happens. For example, the Execute trigger is activated before a form appears on the screen; the Occurrence Gets Focus trigger is activated before the occurrence gets focus and is made available to the user for further work. 

Triggers for postprocessing determine what happens after an event is completed. They are only relevant for the currently active field, key, or occurrence. They are used to code Proc that updates the data after the user leaves a field, a modified key, or a modified occurrence. They are not used for component-level events, such as printing or retrieving data for all painted entities. 

Table 1. Pre- and PostProcessing Triggers Level  |  Preprocessing Trigger  |  PostprocessingTrigger  |  Activation   
---|---|---|---  
Application  |  [Application Execute](ApplicationExecute.md "Trigger that is executed when loading a startup shell for any Uniface application or application server; use for launching the environment and controlling the interaction of the application with the component manager.") |  ApplicationExecute  |  Application started: what to do first, and, if required, last.   
 |  [Start Modification](StartModification.md "Location for handling the processing that should occur whenever a user starts to modifiy a field.") |  |  When the end user tries to modify a field.   
Component  |  [Execute](Execute.md "Location for implementing the Exec operation, which is the default operation for the activate statement.") [Get State](Get_State.md "Location for handling component-specific preprocessing.") |  [Set State](Set_State.md "Location for handling component-specific postprocessing.") |  Start of component: what to do first, and, if required, last.   
Entity  |  [Occurrence Gets Focus](OccurrenceGetsFocus.md "Location for handling the processing that should occur after an occurrence gets focus.") |  [Leave Modified Occurrence](LeaveModifiedOccurrence.md "Entity \(only in form components, not in the Web environment\)") [Leave Modified Key](LeaveModifiedKey.md "Location for handling the processing that should occur after a key \(especially a compound key\) of an occurrence is modified.") [Leave Printed Occurrence](Leave_Printed_Occurrence.md "Location for handling the processing that should occur after an occurrence is printed.") |  For each occurrence when it gets or loses focus.   
Field  |  [Field Gets Focus](FieldGetsFocus.md "For handling the processing that should happen when a field gets focus; usually used for user interface actions such as prompting the user with a hint message, or modifying the way a field is displayed.") |  Value Changed [Leave Field](LeaveField.md "Trigger that defines what happens after a user successfully leaves a field \(that is, after all data validation checks have completed without error\); a negative return value prevents the user leaving the field.") |  For each field when it gets or loses focus.   
Header, trailer, and break frames  |  [Frame Gets Focus](FrameGetsFocus.md "Location for handling the event of the frame getting focus \(this is usually when the frame is about to be printed\).") |  |  For each header, trailer, and break frame when the frame gets focus.   
  
## Example: Modifying a Field

The Start Modification trigger is activated when the end user tries to modify a field; this is _before_ the modification takes place. If the processing in this trigger returns an error, the modifications are not applied. 

![Graphical content.](../images/startmodificationisatrigger.jpg)

If the user leaves a field containing data that has been modified, the structure editor activates the the Validate Field trigger, followed by the Leave Field trigger. 

![Graphical content.](../images/nextfieldtrigger.jpg)