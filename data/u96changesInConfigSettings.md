[📋 Table of Contents](../toc.md)

---

# Uniface 9.6: Changes in Configuration Settings

A number of changes have been made to initialization settings and logicals. 

Table 1. New and Changed Assignment Settings Initialization Setting |  Description |  Introduced in  
---|---|---  
[$NET_FMT](NET_FMT.md "Specify the compression or conversion format of hit data returned from the server to the client.") |  If HIT_META is specified, it converts data to Unicode, not TRX as it did prior to Uniface 9. |  Changed in 9.6.04  
[$NET_TIMEOUT](NET_TIMEOUT.md "Specify the maximum length of time that one or more specified network activities can continue. Activities that can be timed out include establishing a connection to the Uniface Router. or an idle process.") |  You can now set timeouts for a Uniface existence check (uec) and connection verification check (vfy). These timeouts should only be used if required.  |  Changed in 9.6.07  
[$WEBGEN_X_FOR_DEFAULT](WEBGEN_X_FOR_DEFAULT.md "Determines the default value of the x-for placeholder attribute for attached labels in static server pages.") |  Determines the default value of the x-for placeholder attribute for attached labels in static server pages. |  New in 9.6.03  
[$WEBGEN_X_ID_DEFAULT](WEBGEN_X_ID_DEFAULT.md "Determines the default value of the x-id placeholder attribute for fields in static server pages.") |  Determines the default value of the x-id placeholder attribute for fields in static server pages. |  New in 9.6.03  
[$WEBGEN_X_ID_INSNAME](WEBGEN_X_ID_INSNAME.md "Determines whether webgen appends the instance name of the static server page to the id attribute that it generates for the x-id placeholder attribute.") |  Determines whether webgen appends the instance name of the static server page to the id attribute that it generates for the x-id placeholder attribute. |  New in 9.6.03  
[$NLS_DATE_UNIFACE_PARSER](NLSDATE_UNIFACE_PARSER.md "Have Uniface parse specified NLS date formats when numeric input is provided for the day of the month, month, and year. \(By default, the parser supplied by the ICU libraries is used.\)") |  Determines whether date and time fields will be parsed by Uniface rules instead of NLS conventions.  |  New in 9.6.01, X104  
[$LICENSE_OPTIONS](LICENSE_OPTIONS.md "Set options for the Distributed License Manager \(DLM\).") |  New option: LM_LOAD=uniface reverses the default search order and attempts to load from the Uniface PATH (Uniface\bin) first, before attempting to load from the DLM installation path. |  Changed in 9.6.01, X102  
  
Table 2. New and Changed Initialization Settings Initialization Setting |  Description |  Introduced in  
---|---|---  
| |   
[AsynchGui](ASYNCHGUI.md "Improve form appearance for applications using widgets with large ValRep lists.") |  If the AsynchGui initialization setting is 2(Flush), it is not possible to activate a popup form that has the Auto Close property set to True.  |  Changed in 9.6.01, X104  
[ButtonStyle](BUTTONSTYLE.md "Specifies a style for the appearance of buttons and borders in the Uniface toolbar and panels.") |  A new value, User-Defined, has been added, making it possible to control the appearance of panels and toolbars. |  Changed in 9.6.01  
[Menu](menu_ini.md "Set the font, color, and image properties for menus.") |  Set the font, color, and image properties for all menus in the application. |  New in 9.6.01  
[Panel](Panel_ini.md "Set the color and border properties for all panels and toolbars in the application.") |  Set the color and border properties for all panels and toolbars in the application. |  New in 9.6.01  
[[widgets]](_WIDGETS__9B1C4E2D9C6013F6FB77F66CEE71CA5E.html "The \[widgets\] section defines the logical widgets supported by Form and Report components. It is used to map logical to physical widgets, to set default widget properties, and to define custom logical widgets..") |  The widgets section has been updated with definitions for the new widgets:

  * FormContainer=ucontainer
  * HTML=uhtml
  * TabEx=utabex

|  New in 9.6.01  

**Related Information**  

[Uniface 9.5: Changes in Assignment Settings](u95changesInAssignmentSettings.md "A number of changes have been made to assignment settings.")

[Uniface 9.5: Changes in Initialization Settings](u95changesInInitializationSettings.md "A new initialization setting has been added.")

[Uniface 9.4: Changes in Assignment Settings](u94changesInAssignments.md "A number of changes have been made to assignment settings.")

[Uniface 9.3: Changes in Assignment Settings](u93changesInAssignments.md "A number of changes have been made to assignment files and sections.")

[Uniface 9.2: Changes in Assignment Settings](u9201changesInAssignments.md "A number of changes have been made to assignment files and sections.")

[Uniface 9.1: Changes in Assignment Settings](U9101AssignmentSettingsChanges.md "A number of changes have been made to assignment files and sections.")

[Uniface 9.1: Changes in Initialization Settings](U9101InitializationSettingsChanges.md "A number of changes have been made to initialization settings.")