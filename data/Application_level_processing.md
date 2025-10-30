[📋 Table of Contents](../toc.md)

---

# Application-Level Processing 

Application-level processing affects the whole application and refers to processing that occurs in the startup shell or Uniface (Web Application) Server from which the requested components are run.

Application-level processing is coded in the triggers of the startup shell and is executed in response to application-level events, such as starting the application, receiving an asynchronous message, receiving a user input request, or quitting the application. 

Some events, such as asynchronous messages, can be handled at both the application- and the component level. in this case, the lowest level defined takes precedence. 

When an application is started, Uniface creates an instance of the startup shell and activates its Application Execute trigger, which in turn activates a component. The startup shell passes control to the application component but retains control of application-level events and processing, such as application interrupts, or quitting an application. 

You cannot perform database I/O at the application level; this is handled at the component level. A startup shell that does not run a component is meaningless. 

## Programming Application-Level Processing

Most application-level processing is handled in the Application Execute and Asynchronous Interrupt triggers. In the Application Execute trigger, you can write Proc that tells Uniface which component to activate, and you can set up part of your application environment. In the Asynchronous Interrupt triggers trigger, you can trap asynchronous messages from the outside world, such as postmessage requests. 

The startup shell of a desktop application also has triggers that can be activated in response to user requests or by a macro Proc statement. For example, the Menu trigger is activated in response to the macro "^MENU" command.

You can program the following application-level behavior: 

  * Set application-wide environment information, such as which default language to use. 

  * Open specific DBMSs or paths. 

  * Tell Uniface which component (or components) to run first. 

  * Tell Uniface what to do last. (The structure editor returns control to the Application Execute trigger when you exit the last component in the application.) 

  * Handle asynchronous interrupts during the application session. 

  * Handle interrupts from the application user. 

**Related Information**  

[Application Execute](ApplicationExecute.md "Trigger that is executed when loading a startup shell for any Uniface application or application server; use for launching the environment and controlling the interaction of the application with the component manager.")

Asynchronous Interrupt (Application)