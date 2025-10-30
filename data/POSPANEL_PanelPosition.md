[📋 Table of Contents](../toc.md)

---

# Panel Position

Position of the form or application shell panel when displayed at run time. 

Expected Value: |  String of up to 32 characters. Supports Unicode.  
---|---  
Default Value: |  None  
  
|  Value |  Description   
---|---  
Default |  Default position for the platform  
Top |  Top of the window  
Bottom |  Bottom of the window  
Right |  Right side of the window  
Left |  Left side of the window  
Floating |  Panel can float freely  
  
## Description

If you are defining components for use in multiple operating environments, it is recommended that you not set this property, leaving it to the default. The meaning of the definition depends on the GUI being used. 

## Applies To

  * [Startup Shells for Client/Server Applications](apsForApplications.md "An application startup shell is the first object that is executed when a Windows or character mode application is started. It determines how the application is initialized and the first form component that is displayed.")
  * [Forms](formComponents.md "Form components provide the user interface for Windows applications. They are always executed on the local client system and can be modal \(form retains focus until it is closed\) or non-modal \(users can switch focus to other forms\). They can also be used for character-based applications.")