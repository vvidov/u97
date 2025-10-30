[📋 Table of Contents](../toc.md)

---

# InitialFocus

Determines whether the new component instance gets focus (the default) or that focus initially remains with component instance that already had it. Applicable only to non-modal forms. 

Attribute  |  Value   
---|---  
Physical Property Name  |  InitialFocus  
Property Type  |  Boolean  
Dynamic?  |  No  
Default  |  True  
Valid Values  |  True | False  
  
## Description

By default, when a new instance of a form is activated, it gets input focus. However, there are cases when this is undesirable, especially when working with popup forms and secondary windows. By setting the InitialFocus property, you can ensure that input focus initially stays with the form that already has it.

Alternatively, you can implement the same behavior by setting the edit /nofocus in the form being instantiated.

## Example: Creating and Deleting Popup Form that has no Focus

The following example creates a new instance of the form class_editform as a popup form, but does not give the new instance input focus.

     ; ^Detail trigger of FIELD_A
    newinstance "class_editform","pop_instance","windowtype=popup;initialfocus=false"

If FIELD_A loses focus, you can close the "pop_instance" component instance in the Leave Field trigger:

     ; Leave Field trigger of FIELD_A
    deleteinstance "pop_instance"

## Applies To

Non-modal Forms

**Related Information**  

[edit](edit.md "Display the component in preparation for user input.")

Modality