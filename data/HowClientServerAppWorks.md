[📋 Table of Contents](../toc.md)

---

# How a Uniface Desktop Application Works

A desktop application consists of a startup shell and one or more form components, and can also have service and report components that are usually run on a remote server.

In Uniface, the term client/server application refers to a stateful application with a user interface, which can run in a distributed environment. It can be a standalone desktop application, a Windows CE mobile application, or it can be distributed to have service and report components run on network servers and form components run on local workstations or terminals. Although the user interface of desktop applications is usually Windows, it can also be character-based.

Users start the application by executing the startup shell using the Uniface executable. 

When the startup shell is run, it immediately activates a form component and passes control to it. When the form is started, Uniface starts an edit session and creates an in-memory data structure. This represents all the data in all the open forms, including the active path that determines which data is processed. 

## Structure Editor

Processing occurs in response to events in the application's event input queue. This queue is managed by an internal mechanism known as the structure editor. As its name implies, the structure editor is responsible for maintaining the in-memory data structure and ensuring that required processing occurs in response to events in the queue.

Structure editor processing is dependent on the context, meaning that events in the queue are not processed until certain conditions are met. The structure editor recognizes the context and if it is not correct, activates appropriate triggers to set the context correctly, for example, by validating data. If errors are encountered, further processing may be stopped. 

This context can be quite complex because Uniface creates a edit session for each open form. Edit sessions can be nested when one form activates another modal form, and parallel sessions are maintained when non-modal forms are run. The more forms that are open at any one time, the more complicated the in-memory data structure becomes, particularly if non-modal forms are used. 

For more information, see Structure Editor.

## Events and the Event Input Queue

An event is a signal that something specific has happened which may require a response. Events occur in response to: 

  * User actions, such as moving the cursor in the form or editing data. 

  * Asynchronous messages from outside the form. For more information, see [Inter-Component Messaging](asynchMessaging_Intro.md "To communicate with each other asynchronously, Uniface components can send asynchronous messages \(often known as postmessages\). Components can send messages to other components running in the same Uniface Server process, in other client processes, and in shared Uniface Server processes. Messages sent between different processes are transported via the Uniface Router.").

  * Proc instructions in triggers that are executed inside the form.

  * Intelligent behavior in the structure editor itself, especially when one event starts a sequence of other events. The structure editor manages the behavior that is initiated by events, performing data validation and syntax checks when necessary. 

As events occur, they are added to the event input queue. Each event in the queue activates a structure editor function, which is a request for the structure editor to do something. The resulting application behavior depends on whether the behavior is defined by the developer, by the default trigger code, or by Uniface itself. 

For example, if a user presses the Tab key, the structure editor function ^NEXT_FIELD is activated. This causes the structure editor to activate the Next Field trigger for the current field. If the trigger is empty, it moves the cursor to next promptable field. 

Some events occur in sequences. For example, when a user clicks a Store button, this activates a Detail trigger containing a macro "^STORE" command, which activates the ^STORE structure editor function, which initiates a sequence of write events for each occurrence of each entity in the form.