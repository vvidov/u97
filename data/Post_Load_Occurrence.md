[📋 Table of Contents](../toc.md)

---

# Post Load Occurrence

Process an occurrence after it is loaded from an XML stream into a component. 

Characteristic | Description  
---|---  
Trigger abbreviation| PSLO  
Default Proc| udefault.xml  
Default action|  If no Proc code is present in this trigger, there is no action.   
Return values|  Setting $status has no effect on subsequent trigger processing.   
  
## Trigger Activation

The Post Load Occurrence trigger is fired immediately after an occurrence is loaded from an XML stream into a component, and after all On Error triggers caused by validation errors. The new occurrence is available and can be accessed. 

## Description

This trigger tunes the execution of xmlload. You can use it to customize the process of loading an XML stream into a component. For example, an occurrence can be discarded, or the value for a derived field can be calculated. 

**Related Information**  

Uniface XML Stream Processing

Pre Load Occurrence

Pre Save Occurrence

Post Save Occurrence