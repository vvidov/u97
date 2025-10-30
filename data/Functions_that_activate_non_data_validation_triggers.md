[📋 Table of Contents](../toc.md)

---

# Activation of Non-Validation Triggers

Triggers that do not validate data are activated by structure editor functions.

  * When a trigger occurs at several different levels, the lowest level where Proc code is defined takes precedence over any higher levels.

  * Entity- and field-level functions (with the exception of ^REM_OCC) are only valid when the active path ends in a field name. For more information, see Trigger Activation and the Active Path

  * The functions ^CLEAR, ^ERASE, ^QUIT, ^REM_OCC, ^RETRIEVE, and ^RETRIEVE_SEQ do not activate the data validation triggers because the data is discarded by these functions. 

Table 1. Structure Editor Functions That Activate Non-Data Validation Triggers Function  |  Trigger  | Trigger Level  
---|---|---  
^CLEAR  |  Clear  |  Component   
^DETAIL  |  Detail  |  Entity, field   
^ERASE  |  Erase  |  Component   
^HELP  |  Help  |  Entity, field   
^MENU  |  <Menu> |  Application, component, entity, field   
^PRINT  |  Print  |  Component   
^PULLDOWN  |  Pulldown  |  Application, component   
^QUIT  |  Quit  |  Component   
^REM_OCC  |  <Remove Occurrence> |  Entity   
^RETRIEVE  |  Retrieve  |  Component   
^RETRIEVE_SEQ  |  <Retrieve Sequential> |  Component   
^SWITCH_KEY  |  <Switch Keyboard> |  Application   
^USER_KEY  |  <User Key> |  Application, component