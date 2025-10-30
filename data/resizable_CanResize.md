[📋 Table of Contents](../toc.md)

---

# Resizable

Determines whether the form or application window can be resized at runtime. 

CanResize=Default | True | False

|  Value |  Description   
---|---  
Default |  Undefined. The default is used.  
True |  Window can be resized by dragging the window borders.  
False |  Window cannot be resized.  
  
## Usage

Dynamic? |  No  
---|---  
Dependencies: |  For startup shells, if Resizable is True, Dialog Type is set to False, and vice versa. For form components, if Resizable is True, Window Type cannot be set to Dialog or Tab, and vice versa.  
  
## Applies To

  * [Startup Shells for Client/Server Applications](apsForApplications.md "An application startup shell is the first object that is executed when a Windows or character mode application is started. It determines how the application is initialized and the first form component that is displayed.")
  * [Forms](formComponents.md "Form components provide the user interface for Windows applications. They are always executed on the local client system and can be modal \(form retains focus until it is closed\) or non-modal \(users can switch focus to other forms\). They can also be used for character-based applications.")

**Related Information**  

[Dialog Window](dialogWindow_Dialog.md "A dialog window is a modal, non-resizable window used to display forms as dialog boxes, which are typically used to display or retrieve a limited amount of information.")

Window Type