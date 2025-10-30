[📋 Table of Contents](../toc.md)

---

# Pre Load Occurrence

Process an occurrence before it is loaded from an XML stream into a component. 

Characteristic | Description  
---|---  
Trigger abbreviation| PRLO  
Default Proc| udefault.xml  
Default action|  If no Proc code is present in this trigger, there is no action.   
Return values| The value of $status has no effect on the structure editor.   
  
## Trigger Activation

The Pre Load Occurrence trigger is fired immediately before an occurrence is loaded from an XML stream into a component. The new occurrence is not yet available and cannot be accessed. 

## Description

This trigger tunes the execution of xmlload. You can use it to customize the process of loading an XML stream into a component.

**Related Information**  

[Post Load Occurrence](Post_Load_Occurrence.md "Process an occurrence after it is loaded from an XML stream into a component.")

Pre Save Occurrence

[Post Save Occurrence](Post_Save_Occurrence.md "Process an occurrence after it is saved from a component into an XML stream.")

Uniface XML Stream Processing