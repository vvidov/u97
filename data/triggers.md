[📋 Table of Contents](../toc.md)

---

# Triggers

Triggers are containers for Proc code that are executed when an event occurs (such as a user action, Proc statement, asynchronous interrupt, or GUI event). 

Triggers can be activated by user input (data entry, structure editor function, GUI event), Proc statements, structure editor logic, or external events, such as an asynchronous interrupt. With the exception of operation triggers, the trigger name usually reflects it's activation event. Operation triggers, such as Operations, Local Proc Modules, and Occurrence Operations contain user-defined Proc modules that are executed only when called by Proc.

Uniface distinguishes between _standard triggers_ , which are executed in response to standard events that Uniface recognizes, and _extended triggers_ , which are executed in response to a call from an OWI widget when a GUI event takes place.

## Default Code and Behavior

When you first create a new entity, field, component, or startup shell, Uniface provides as set of available triggers and initializes it with default Proc code. No default code is provided for menu triggers because the behavior for a menu item needs to be specified for each item. 

Uniface enables you to customize the default Proc code that is used in these definitions.

If a trigger event occurs and no trigger is defined, Uniface behaves as if equivalent Proc has been defined in a trigger. For example, if no Accept trigger has been defined and an accept event occurs, Uniface behaves as if the following Proc were defined:

    ;trigger Accept
       return 0

**Subtopics**

  * [Events and Triggers](eventsAnTriggers.md)  
An event can be part of another event, thereby activating cascaded processing.
  * [Trigger Inheritance](TriggerInheritance.md)  
Entity-level triggers and field-level triggers can be defined in the application model definitions for the entity or field. Modeled component entities and fields automatically inherit the triggers. If the model definitions are changed, the new definitions are recognized when the component is recompiled. 
  * Standard Triggers  
Standard triggers are locations for Proc code that is executed in response to events. 
  * [Extended Triggers](Extended_triggers_1.md)  
Extended triggers are Proc modules that are executed in response to calls from a widget when a GUI event takes place. They are available for the drag-and-drop, form container, grid, map, tabex, tree, and OCX container widgets, and for some DSP widgets.
  * [Proc in Triggers](Proc_statements_in_triggers_IS.md)  
To write Proc code, you need to know which trigger is best suited for a particular task. This is especially true for Proc statements that involve I/O or that manipulate the hitlist. 
  * Trigger Activation  
Triggers can be activated by events originating from user actions (including structure editor functions), Proc statements, structure editor logic, and external events (such as asynchronous interrupts).

**Related Information**  

[Structure Editor](Structure_editor_and_active_path.md "The structure editor is the event handler for form components. It maintains the in-memory data structure that represents the data in the open forms. It does so by processing the event input queue, ensuring that required processing occurs in response to events in the queue.")