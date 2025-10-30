[📋 Table of Contents](../toc.md)

---

# Session Panel

Specifies a panel that is available for the duration of the application session, even if a panel has been specified for the current component, or a toolbar definition exists.

Expected Value: |  Panel name. String of up to 32 characters. Supports Unicode.  
---|---  
Default Value: |  None  
  
## Usage

Dynamic? |  No, but the panel can be shown or hidden using Gold `[X]` (^ATTRIBUTE)  
---|---  
Dependencies: |  PanelType initialization setting enables or disables the session panel and controls its position. When set to No or None, the session panel is disabled and cannot be shown or hidden.   
  
## Description

The exact appearance of the session panel depends on the platform. On Windows, it is possible to configure the location and appearance of the session panel using initialization settings:

  * [PanelType](PANELTYPE.md "Enables or disables the session panel, and controls its position.")
  * [ButtonStyle](BUTTONSTYLE.md "Specifies a style for the appearance of buttons and borders in the Uniface toolbar and panels.")
  * [PanelColor](PANELCOLOR.md "Determines the background color of panels.")

If the PanelType setting is not present, the session panel is displayed as a floating panel.

## Applies To

  * [Startup Shells for Client/Server Applications](apsForApplications.md "An application startup shell is the first object that is executed when a Windows or character mode application is started. It determines how the application is initialized and the first form component that is displayed.")

**Related Information**  

[Panels](PANELS.md "Panels are global objects that contain buttons to execute structure editor functions and operations on the active form. They are typically used to create toolbars for form components, and pop-up menus and floating panels for startup shells.")