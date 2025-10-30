[📋 Table of Contents](../toc.md)

---

# ExtendedSel

Determines whether Windows multiple selection conventions can be used in a list widget. 

Value |  Meaning  
---|---  
True |  The user can select multiple items using Windows multi-select conventions: 

  * To select multiple items individually, hold the `[Ctrl]` key down and click each item to be selected
  * To select a contiguous group of items, hold the `[Shift]` key down and select the first item, then the last item.

False |  The user can select multiple items by clicking an item. Each clicked item is added to the selection, or removed if it was already selected.   
Attribute |  Value  
---|---  
Physical Property Name| ExtendedSel  
Property Type| boolean  
Dynamic?| No  
Default value| False  
  
## Description

If a list field contains subfields, and these are enabled by the syntax mode, the user can select multiple items by clicking items individually. This is equivalent to ExtendedSel=false. 

The ExtendedSel property enables the user to use the more-familiar Windows conventions for multiple selection.

The property must be set manually. 

  1. In the Widget Properties dialog, click More. Add the property EXTENDEDSEL and set the value to True.

  2. To control the minimum and maximum number of items that can be selected, do one or both of the following:

     * Set the Field Syntax to REP, for example REP(1-5) (minimum is 1, maximum is 5) 

     * Set the Field Interface to use subfields, for example VC5(50) (total length of the selected items must fit in the field length)

Although it is possible for the user to choose multiple items, if more than the allowed maximum number of items is selected, when leaving the field the user will get the following error:

Error 0130 - Error on field <FldName>; too many subfields specified.

## Applies To

List Box