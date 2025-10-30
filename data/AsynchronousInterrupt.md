[📋 Table of Contents](../toc.md)

---

# Asynchronous Interrupt (Application)

Location for handling asynchronous interrupts that come from outside the application, such as messages from other components. 

Characteristic |  Description  
---|---  
Trigger abbreviation|  ASYN  
Default Proc|  UAPPLDEF default startup shell   
Default action|  If no Proc code is present in this trigger, there is no action.   
Return values|  The value of $status has no effect on the structure editor.   
  
## Trigger Activation

The Asynchronous Interrupt trigger is activated by an asynchronous event in the applications event input queue when the component-level Asynchronous Interrupt trigger is empty. 

## Description

Use this trigger to handle application-level actions for dealing with any real-time actions, such as updating with rapidly changing information. 

Asynchronous interrupts can also be trapped at component level in the component-level Asynchronous Interrupt trigger. The application-level Asynchronous Interrupt trigger is activated only if the Asynchronous Interrupt trigger for the component currently being processed is empty. 

**Related Information**  

[Asynchronous Interrupt (Component)](AsynchronousInterrupt2.md "Location for handling, at the component level, asynchronous interrupts that come from outside the application.")

[Inter-Component Messaging](asynchMessaging_Intro.md "To communicate with each other asynchronously, Uniface components can send asynchronous messages \(often known as postmessages\). Components can send messages to other components running in the same Uniface Server process, in other client processes, and in shared Uniface Server processes. Messages sent between different processes are transported via the Uniface Router.")