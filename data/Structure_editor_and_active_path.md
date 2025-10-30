[📋 Table of Contents](../toc.md)

---

# Structure Editor

The structure editor is the event handler for form components. It maintains the in-memory data structure that represents the data in the open forms. It does so by processing the event input queue, ensuring that required processing occurs in response to events in the queue.

Structure editor processing is dependent on the context, meaning that events in the queue are not processed until certain conditions are met. The structure editor recognizes the context and if it is not correct, activates appropriate triggers to set the context correctly, for example, by validating data. If errors are encountered, further processing may be stopped. 

This context can be quite complex because Uniface creates a edit session for each open form. Edit sessions can be nested when one form activates another modal form, and parallel sessions are maintained when non-modal forms are run. The more forms that are open at any one time, the more complicated the in-memory data structure becomes, particularly if non-modal forms are used. 

When an application is started, this event is inserted in the even queue, which causes the structure editor to activate the Application Execute trigger. This trigger must contain a Proc command to activate a form. When the form is started, Uniface starts an edit session and creates an in-memory data structure. This represents all the data in all the open forms, including the active path that defines the data on which processing occurs. Structure editor processing can affect the active path. 

## Events and the Event Input Queue

An event is a signal that something specific has happened which may require a response. Events occur in response to: 

  * User actions, such as moving the cursor in the form or editing data. 

  * Asynchronous messages from outside the form. For more information, see [Inter-Component Messaging](asynchMessaging_Intro.md "To communicate with each other asynchronously, Uniface components can send asynchronous messages \(often known as postmessages\). Components can send messages to other components running in the same Uniface Server process, in other client processes, and in shared Uniface Server processes. Messages sent between different processes are transported via the Uniface Router.").

  * Proc instructions in triggers that are executed inside the form.

  * Intelligent behavior in the structure editor itself, especially when one event starts a sequence of other events. The structure editor manages the behavior that is initiated by events, performing data validation and syntax checks when necessary. 

As events occur, they are added to the event input queue. Each event in the queue activates a structure editor function, which is a request for the structure editor to do something. The resulting application behavior depends on whether the behavior is defined by the developer, by the default trigger code, or by Uniface itself. 

For example, if a user presses the Tab key, the structure editor function ^NEXT_FIELD is activated. This causes the structure editor to activate the Next Field trigger for the current field. If the trigger is empty, it moves the cursor to next promptable field. 

Some events occur in sequences. For example, when a user clicks a Store button, this activates a Detail trigger containing a macro "^STORE" command, which activates the ^STORE structure editor function. which initiates a sequence of write events for each occurrence of each entity in the form. 

**Subtopics**

  * [Input to the Structure Editor](Input_to_the_structure_editor.md)  
For every structure editor action, there is an event which causes it. The event is an input to the structure editor and can come from user actions, asynchronous messages, Proc instructions, and intelligent behavior in the structure editor itself .
  * [Structure Editor Functions](structureEditorFunctions.md)  
A structure editor function is a request for the structure editor to perform the indicated action. It is processed by the structure editor when its associated event reaches the front of the event input queue. 
  * Structure Editor Processing  
Structure editor processing is dependent on the context, meaning that structure editor functions are not processed until certain conditions are met. The structure editor recognizes the context and if it is not correct, activates appropriate triggers to set the context correctly, for example, by validating data. If errors are encountered, further processing may be stopped. 
  * [Processing Rules for Data Validation](Data_validation_and_processing_rules.md)  
This section summarizes the rules of data validation and structure editor processing used by Uniface. Data validation occurs in a specific sequence that is determined by the active path, the type of validation, and the way validation was started. 
  * [Cursor Positioning](cursorPositioning.md)  
The structure editor has to decide where to position the cursor after processing. Some Proc statements and structure editor functions change the active path. 
  * [Influencing Application Behavior](Influencing_application_behavior.md)  
Once a function reaches the structure editor and is processed, the resulting behavior of your application depends on whether the behavior is defined by the developer, by the default trigger code, or by Uniface itself.