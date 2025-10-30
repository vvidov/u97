[📋 Table of Contents](../toc.md)

---

# Startup Shell Triggers

All startup shells share a common set of triggers that can be used to code the behavior of the application or server when it starts, activates a component operation, or receives a message. 

The following triggers can be used in all types of startup shells:

  * [Application Execute](ApplicationExecute.md "Trigger that is executed when loading a startup shell for any Uniface application or application server; use for launching the environment and controlling the interaction of the application with the component manager.")
  * Asynchronous Interrupt (Application)

## Application Shell Triggers

Windows and character-based applications provide additional triggers for handling user interactions:

  * Menu (Application)
  * Pulldown (Application)
  * Switch Keyboard
  * User Key (Application)

## Server Shell Triggers

Server startup shells, the following triggers enable you to define generic behavior before and after activating a component operation in a web environment. Typically, this would include authenticating the user of the web application.

  * Pre Request
  * Post Request

## Mobile Triggers

The mobile app shell has no triggers.