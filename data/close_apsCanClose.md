[📋 Table of Contents](../toc.md)

---

# Close

Determines how the application window is closed.

CanClose=Default | On | Off | Async | Application Shell

|  Value |  Description   
---|---  
Default |  Undefined. The default will be used.  
True |  The user can close the application window by clicking the Close button in the title bar or choosing Close from the system menu, or by pressing `[Alt+F4]`.  
False |  The user can only close the application by pressing Cancel or ^Quit (Gold+Q). The Close button (if visible) is disabled.  
Async |  The Async Interrupt trigger of the current component is activated when the application is closed.  
Application Shell |  The Async Interrupt trigger of the startup shell is activated when the application is closed.  
  
## Usage

Dynamic? |  No  
---|---  
Dependencies: |  Caption and System Menu must be True.   
  
## Description

A Close button is visible only if System Menu is true. If Close is False, the button is disabled.

If you choose Asynch or Application Shell, you need to ensure that the appropriate Async Interrupt trigger contains the code to be performed when the application exits. 

## Applies to

  * [Startup Shells for Client/Server Applications](apsForApplications.md "An application startup shell is the first object that is executed when a Windows or character mode application is started. It determines how the application is initialized and the first form component that is displayed.")

**Related Information**  

System Menu

Caption

[Asynchronous Interrupt (Application)](AsynchronousInterrupt.md "Location for handling asynchronous interrupts that come from outside the application, such as messages from other components.")

[Asynchronous Interrupt (Component)](AsynchronousInterrupt2.md "Location for handling, at the component level, asynchronous interrupts that come from outside the application.")