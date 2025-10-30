[📋 Table of Contents](../toc.md)

---

# Field Gets Focus

For handling the processing that should happen when a field gets focus; usually used for user interface actions such as prompting the user with a hint message, or modifying the way a field is displayed. 

Characteristic |  Description  
---|---  
Trigger abbreviation|  FGF  
Default Proc|  udefault.xml  
Default action|  If no Proc code is present in this trigger, there is no action.   
Return values|  The value of $status has no effect on the structure editor.   
  
## Trigger Activation

The Field Gets Focus trigger can be activated in several ways: 

  * When a mouse click positions the cursor within the field. 

  * When the scroll bar is used to move through multiple occurrences. 

  * When a structure editor function (such as ^FIELD) positions the cursor within the field. 

  * When the active path changes by way of a Proc instruction such as $prompt, setocc, and so on. 

The Field Gets Focus trigger is _not_ activated when the cursor is positioned using arrow keys (character mode). 

If the field that previously had focus was in another occurrence, Uniface first activates the Occurrence Gets Focus trigger and then the Field Gets Focus trigger. 

When the scroll bar is used to move through multiple occurrences of an entity, the Field Gets Focus trigger for the first field in each new current occurrence is activated. If the previous occurrence did not have focus when the scroll bar was first used, the Field Gets Focus trigger in the first field of that occurrence is activated before the trigger in the new current occurrence. 

## Description

One of the primary uses of this trigger is to visually indicate the current field (for example using $fieldproperties or fieldvideo) or to display useful information when the cursor enters the field. 

In the Field Gets Focus trigger, you should not use Proc instructions that change the current occurrence (for example, setocc, retrieve, or clear). The Leave Field trigger is usually a better place for this kind of action. 

The following example uses a message/hint statement to display a helpful message: 

     ; trigger: Field Gets Focus
    message/hint "5 digit correspondence code"

**Related Information**  

[fieldsyntax](fieldsyntax.md "Set the syntax attributes of the specified field.")

Leave Field

Occurrence Gets Focus