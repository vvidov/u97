[📋 Table of Contents](../toc.md)

---

# Input to the Structure Editor

For every structure editor action, there is an event which causes it. The event is an input to the structure editor and can come from user actions, asynchronous messages, Proc instructions, and intelligent behavior in the structure editor itself .

## User Input

All input from outside, whether it is user input or an asynchronous interrupt reaches the structure editor via an event input queue. 

The application routes keystrokes and mouse clicks through a keyboard translation table. If the input matches an entry in the translation table, it is translated to logical input that the structure editor can understand. This logical input is added to the event input queue. When the input reaches the front of the input queue, it is processed by the structure editor. 

## Input from Proc code

If the structure editor activates a trigger containing Proc code, the Proc interpreter executes the Proc code and then returns control to the structure editor, which performs any remaining tasks given it by the Proc code. When the structure editor has completed all its tasks, control returns to the application user and the structure editor waits for the next input. 

The Proc interpreter guides the structure editor on the basis of the Proc statements it interprets. This is another type of input to the structure editor. 

## Input from Intelligent Behavior in the Structure Editor

Events that cause the structure editor to work are registered inside the structure editor with Boolean flags. These flags enable the structure editor to know which events have happened and therefore, which triggers to activate. Some of these flags can be checked in Proc. For example, the occurrence modification flag can be checked using $occmod. 

Thus, if a user enters data in an empty primary key field and then tries to leave the modified primary key, the following events occur: 

  * The structure editor activates the field-level Start Modification trigger the moment that the first character is entered. In this trigger, you can code Proc to check the validity of the data entry (for example, you can check for the first character entered). 

  * The entered data is checked against the data type restrictions to prevent, for example, characters being entered in numeric fields. 

  * The structure editor sets flags so that it knows that the Validate Field, Validate Key, Leave Modified Key, Validate Occurrence, and the Leave Modified Occurrence triggers must also be activated, because the user is modifying a primary key field and an occurrence. 

  * When the user tries to leave the field, the structure editor carries out syntax checks on the data in the field. If a syntax definition does not exist for a field, the default syntax restriction for each data type is applied, such as only digits being allowed in numeric fields, only valid dates in date fields, and so on. 

  * If the field complies with the syntax definition, the structure editor activates the Validate Field trigger for that field if validation is needed. 

  * If validation succeeds, the Leave Field trigger for that field is activated. 

  * If the user is allowed to leave the field, the structure editor activates the Validate Key trigger. 

  * If validation of the key succeeds, the structure editor activates the Leave Modified Key trigger. 

  * If the Leave Modified Key trigger completes successfully, the structure editor activates the Validate Occurrence trigger. 

  * If validation of the occurrence succeeds, the structure editor activates the Leave Modified Occurrence trigger. 

As a general guideline, when a sequence of processing is set up by one or more events, the structure editor always activates the most immediate trigger first (the trigger associated with the most recent event in the chain). So, if a user enters data in an empty primary key field, then tries to leave the occurrence with ^NEXT_OCC, the structure editor activates the field-level Validate Field trigger first. 

![Note icon](../images/note_icon.gif)Note:  The specific data validation triggers (Validate Field, Validate Key, and Validate Occurrence) are important. The structure editor always carries out data type, syntax, and ValRep checks before activating these triggers. For more information, see [Data Validation](Data_validation1.md "Uniface validates modified data to ensure that it is correct, meaning that it conforms to the declarative and procedural rules defined by the developer. Declarative validation is based on model-level definitions for your fields and entities. Procedural validation is provided by the Validate triggers. Validation can be initiated explicitly or implicitly.").

After the immediate level, the structure editor generally goes to the lowest level then works up to the highest level. For example, a primary key is a subset of an occurrence, so the Leave Modified Key trigger is at a lower level than the Leave Modified Occurrence trigger. 

If the user has left the field with the ^NEXT_OCC function or equivalent mouse action, the structure editor knows it also has to give focus to the next occurrence (if there is a next occurrence). Accordingly, the last trigger to be activated in this chain of events is the Occurrence Gets Focus trigger. 

For any given event there is a finite series of effects, and for each of these effects there is a finite series of other effects. For more information see the detailed descriptions of triggers and Proc statements.

**Related Information**  

Triggers: Standard

Proc: Statements

Keyboard Translation Tables