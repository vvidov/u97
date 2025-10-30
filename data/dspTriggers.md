[📋 Table of Contents](../toc.md)

---

# Triggers in Dynamic Server Pages

Triggers in dynamic server pages can be fired by the system or in response to user actions. DSP widgets have interactive triggers that may be executed on the server or on the client, depending on how they are implemented.

## Standard Triggers

Standard triggers in DSPs are implemented in Proc. Most are non-interactive can are executed on the server in response to system events. However, the Detail trigger is interactive and is fired in response to a user clicking the field. It can be implemented in either Proc for server-side execution or JavaScript for client-side execution.

The following triggers are actually containers for Proc modules and are never fired as such: 

  * Defines
  * Local Proc Modules
  * Operations
  * Collection Operations
  * Occurrence Operations
  * Extended Triggers

Table 1. Standard Triggers in Dynamic Server Pages Component Object |  Triggers  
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

  * Detail
  * On Error
  * Format
  * Deformat
  * Encrypt
  * Decrypt
  * Validate Field

  * Defines
  * Local Proc Modules

## Interactive Triggers

With the exception of the field-level Detail trigger, interactive triggers are widget-specific extended triggers, such as OnChange, OnFocus, and OnBlur, and they must be defined in the Extended Triggers trigger of the field. 

When defined with the webtrigger Proc instruction, interactive triggers are executed on the client and must be coded using JavaScript. When defined with the trigger Proc statement, they are executed on the server and must be coded in Proc. For more information, see [Client-Side Triggers and Operations](ClientSideTriggersAndOperations.md "Client-side triggers and operations are run in the browser on the client and are implemented in JavaScript. They can be used only in dynamic server pages.").

Interactive triggers can be explicitly invoked in Proc using the callfieldtrigger statement.

Table 2. Interactive Triggers per Widget Widget |  Triggers  
---|---  
[Detail (Field)](Detail_field_level.md "Location for reacting to ^DETAIL structure editor function, field level.") |  OnEdit |  OnChange |  OnFocus |  OnBlur |  OnClick |  OnDblClick |  OnKeyPress |  OnSyntaxError |  OnSyntaxErrorResolved  
AttributesOnly |  X |  |  X |  X |  X |  X |  X |  X |  |    
Checkbox |  |  |  X |  X1 |  X1 |  |  |  |  X |  X  
CommandButton |  X |  |  |  X1 |  X1 |  |  |  |  |    
Datepicker |  |  |  X |  X1 |  X1 |  |  |  |  |  X  
DropdownList |  |  |  X |  X1 |  X1 |  |  |  |  |  X  
DspContainer |  |  |  X |  |  |  |  |  |  |    
EditBox |  X |  X |  X |  X1 |  X1 |  |  |  |  |  X  
FlatButton |  X |  |  |  |  |  |  |  |  |    
ListBox |  |  |  X |  X1 |  X1 |  |  |  |  |  X  
Password |  X |  |  X |  X1 |  X1 |  |  |  |  |  X  
Picture |  X |  |  |  |  |  |  |  |  |    
PictureButton |  X |  |  |  |  |  |  |  |  |    
RadioGroup |  |  |  X |  X1 |  X1 |  |  |  |  |  X  
RawHTML |  X |  |  |  |  |  |  |  |  |    
StaticText |  X |  |  |  |  |  |  |  |  |    
TextArea |  X |  |  X |  X1 |  X1 |  |  |  |  |  X  

**Related Information**  

Dynamic Server Pages

____________________

1|  Applicable only for the HTML5 widget, not the Dojo widget.  
---|---