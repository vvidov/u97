[📋 Table of Contents](../toc.md)

---

# Application Execute

Trigger that is executed when loading a startup shell for any Uniface application or application server; use for launching the environment and controlling the interaction of the application with the component manager. 

Characteristic |  Description  
---|---  
Trigger abbreviation|  APPL  
Default Proc|  udefault.xml  
Default action|  If no Proc code is present in this trigger, there is no action.   
Return values|  As the application ends, if the value of $status is negative, Uniface reports an error. Values in the range in the range 32,768 through 65,535 are also regarded as being negative.   
  
## Trigger Activation

The Application Execute trigger is the first trigger that is activated in a Uniface application. 

## Description

The Proc code in the Application Execute trigger is responsible for handing control of the application to the component manager. This can happen in several ways: 

  * If an activate (or run) statement is encountered that starts a modal form. 

  * After the last activate of a sequence of non-modal forms.

  * If the end of the Application Execute trigger is reached without encountering a run statement (regardless of the value of $status). 

The Application Execute trigger often includes statements that set the language and library. Be aware that if you explicitly set the $language and $variation codes in this or any other trigger, the application ignores the corresponding settings in the applicable assignment files. 

This trigger should also be used for opening any database used, if they require explicit logon information. For example: 

     open "|scott|tiger","orapath"

**Related Information**  

[apexit](apexit.md "Ends the application session immediately.")

Execute