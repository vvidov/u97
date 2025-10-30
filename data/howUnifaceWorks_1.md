[📋 Table of Contents](../toc.md)

---

#  Uniface Application Processing

A Uniface application may be started by running a startup shell or activating a component. What happens next depends on the type of component, the user actions and system events, and the scripted instructions for responding to those events. 

When Uniface receives a request for an component, it creates an instance of the specified component using the definitions of the runtime object, and executes the default or requested Proc module. 

Uniface has its own scripting language, called Proc, which is used to program application behavior. The Proc language encapsulates complex processing (such as SQL and transaction handling) into single instructions, making it possible to program complex behaviors quickly and easily. 

Proc modules are named collections of Proc code of different types:

  * Triggers are executed in response to specific user and system events. 

Interactive triggers are executed in response to user actions (the user clicks a button or moves a cursor). 

System triggers are executed in response to system events (the validation trigger of an occurrence is executed only when the validation trigger of a modified field has successfully completed).

  * Operations and entries are executed only when they are explicitly invoked by a Proc instruction or external component. They are analogous to methods in other programming languages.

## Web and Mobile Apps

Web and mobile apps are stateless, and rely on a native browser to interpret events and communicate between the client browser and the server. Uniface generates HTML to be displayed in the browser. The first time a page is loaded, it also includes a JavaScript-based runtime engine to control Uniface application behavior in the browser. 

Some triggers and operations can be implemented as JavaScript and executed solely in the browser, while Proc is used for server-side triggers and operations.

## Desktop Applications

For desktop applications, the mechanism Uniface uses to receive and interpret events, and ensure that all processing occurs correctly, is the structure editor. The structure editor is the event handler for form components. It manages the external data structure that exists when a component contains data. 

For example, if a user changes data in a field, this change is made in the external data structure (which resides in memory). The structure editor implicitly executes some triggers to perform data validation or syntax checking. 

User interface controls, such as keystrokes, function keys, and menu items are mapped to structure editor functions, which activate specific triggers. Structure editor functions can also be executed by Proc code.

**Related Information**  

Structure Editor

Trigger Activation

Proc Language

[Executing Logic in the Browser](ExecutingLogicInBrowser.md "Uniface provides extensive support for executing logic in the browser, making it possible to reduce unnecessary data exchange between the client and the server.")

Race Conditions and Data Blocking