[📋 Table of Contents](../toc.md)

---

# Dialog Type

Determines whether the application window is treated as a Microsoft Windows dialog box, so the window is not resizable. 

dialog=Default | True | False

|  Value |  Description   
---|---  
Default |  Undefined. The default value is used.  
True |  The application window is given the default Windows properties for a dialog box, so the window is not resizable  
False |  The application window is a normal window type and can be resized by dragging the window borders.  
  
## Usage

Dynamic? |  No  
---|---  
Dependencies: |  If Resizable is True, Dialog Type is set to False, and vice versa.  
  
## Applies To

  * [Startup Shells for Client/Server Applications](apsForApplications.md "An application startup shell is the first object that is executed when a Windows or character mode application is started. It determines how the application is initialized and the first form component that is displayed.")
  * Forms

**Related Information**  

Resizable