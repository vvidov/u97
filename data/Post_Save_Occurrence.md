[📋 Table of Contents](../toc.md)

---

# Post Save Occurrence

Process an occurrence after it is saved from a component into an XML stream.

Characteristic | Description  
---|---  
Trigger abbreviation| PSSO  
Default Proc| udefault.xml  
Default action|  If no Proc code is present in this trigger, there is no action.   
Return values|  Setting $status has no effect on trigger processing.   
  
## Trigger Activation

The Post Save Occurrence trigger is fired immediately after an occurrence is saved from a component into an XML stream.

## Description

This trigger tunes the execution of xmlsave. You can use it to customize the process of saving a component into an XML stream. 

**Related Information**  

Uniface XML Stream Processing

Pre Save Occurrence

Pre Load Occurrence