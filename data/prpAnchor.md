[📋 Table of Contents](../toc.md)

---

#  Anchor 

Determines whether a label moves with its associated field when the field is repositioned.

Anchor= On | Off

Example: .L=ulabel(anchor=on)

Value  |  Description  
---|---  
Off |  Label remains in its original position even when its associated field is moved.  
On |  Label is moved with its associated field when the field is repositioned. The label is not resized.  
  
## Description

A component field may be repositioned when: 

  * It is moved in Proc using the $paintedfieldproperties function

  * The Attach to Window Border property of the field is set, and its parent form or attached split bar is resized 

If the field has an associated label, the label is not moved, which can result in an odd appearance or overlapping fields and labels.

You can alter this behavior by setting Anchor to on in the usys.ini file. For example:

     .L=ulabel(transparency=off;labelfont=label;InheritColors=true; anchor=on)

This sets the property for all labels in the application. It is not possible to set Anchor for individual labels. 

When Anchor is true, you need to take special care when designing a form with split bars. The split bar must not be positioned between the label and the fieldboth field and label need to be located in the same area to avoid unpredictable behavior.

## Applies To

  * [Label](Label.md "A label object displays text on a component.")