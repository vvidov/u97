[📋 Table of Contents](../toc.md)

---

# Panel

This property specifies the name of the panel that is displayed with the form or application shell at runtime. 

Expected Value: |  Panel name. String of up to 32 characters. Supports Unicode.  
---|---  
Default Value: |  None  
  
## Description

For a startup shell, this defines a pop-up panel that is available for the entire application when the user clicks the menu mouse button. 

In addition to the pop-up panel, the user can access the session panel (defined on the startup shell) and the form panel (defined on component). 

## Applies To

  * [Startup Shells for Client/Server Applications](apsForApplications.md "An application startup shell is the first object that is executed when a Windows or character mode application is started. It determines how the application is initialized and the first form component that is displayed.")
  * [Forms](formComponents.md "Form components provide the user interface for Windows applications. They are always executed on the local client system and can be modal \(form retains focus until it is closed\) or non-modal \(users can switch focus to other forms\). They can also be used for character-based applications.")

**Related Information**  

[Panels](PANELS.md "Panels are global objects that contain buttons to execute structure editor functions and operations on the active form. They are typically used to create toolbars for form components, and pop-up menus and floating panels for startup shells.")