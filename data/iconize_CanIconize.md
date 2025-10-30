[📋 Table of Contents](../toc.md)

---

# Iconize

Determines whether the user can minimize the form or application window can be minimized at run time, and enables the Minimize/Restore button in the title bar. 

CanIconize=Default | True | False

|  Value |  Description   
---|---  
Default |  Undefined. The default value is used.  
True |  The user can minimize the window by clicking the Minimize/Restore button in the title bar or by selecting the appropriate option in the system menu.   
False |  The user cannot minimize the window. The Minimize button (if visible) is disabled.  
  
## Usage

Dynamic? |  No  
---|---  
Dependencies: |  Caption and System Menu must be True. If both Maximize and Iconize properties are False, the Minimize/Restore and Maximize/Restore buttons are not displayed in the title bar.  
  
## Applies To

  * [Startup Shells for Client/Server Applications](apsForApplications.md "An application startup shell is the first object that is executed when a Windows or character mode application is started. It determines how the application is initialized and the first form component that is displayed.")
  * [Forms](formComponents.md "Form components provide the user interface for Windows applications. They are always executed on the local client system and can be modal \(form retains focus until it is closed\) or non-modal \(users can switch focus to other forms\). They can also be used for character-based applications.")

**Related Information**  

Maximize

Caption

System Menu