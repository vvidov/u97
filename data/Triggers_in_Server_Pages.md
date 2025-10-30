[📋 Table of Contents](../toc.md)

---

# Triggers in Static Server Pages

Most triggers in static server pages (USPs) are non-interactive triggers that are fired in response to system events. Only the field-level Detail trigger for a Button widget is interactive and is fired in response to a user action. 

In USPs, all triggers are implemented as Proc code and executed on the server.

An empty Execute trigger contains an implicit edit statement. In static server pages, the edit statement is treated as a webget followed by a webgen statement. 

The following triggers are actually containers for Proc modules and are never fired as such: 

  * Defines
  * Local Proc Modules
  * Operations
  * Collection Operations
  * Occurrence Operations
  * Extended Triggers

Table 1. Triggers Available in Server Pages Level |  Triggers  
---|---  
Component | 

  * Execute
  * Get State
  * Set State
  * Asynchronous Interrupt

  * Defines
  * Local Proc Modules
  * Operations

Entity | 

  * Lock
  * On Error
  * Read
  * Delete
  * Delete Up
  * Write
  * Write Up
  * Validate Occurrence
  * Validate Key
  * Pre Load Occurrence
  * Post Load Occurrence
  * Pre Save Occurrence
  * Post Save Occurrence

  * Defines
  * Collection Operations
  * Occurrence Operations
  * Local Proc Modules

Field | 

  * Detail (Supported on the Button widget)
  * On Error
  * Format
  * Deformat
  * Encrypt
  * Decrypt
  * Validate Field

  * Defines
  * Local Proc Modules

**Related Information**  

[Static Server Pages](Server_Pages.md "Static Server Page components define the user interface of web application pages that must be processed as complete pages.")

[Triggers in Dynamic Server Pages](dspTriggers.md "Triggers in dynamic server pages can be fired by the system or in response to user actions. DSP widgets have interactive triggers that may be executed on the server or on the client, depending on how they are implemented.")