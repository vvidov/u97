[📋 Table of Contents](../toc.md)

---

# OnEdit

Determines whether the OnEdit extended trigger is fired for this widget. By default, it is False.

"OnEdit= True | False"

## Usage

Attribute  |  Value   
---|---  
Physical Property Name  |  OnEdit  
Property Type  |  Boolean  
Dynamic?  |  Yes   
Default  |  False  
Valid Values  |  True | False  
  
## Description

When the OnEdit property is set to true, the EditDelay property is also applied, which determines whether the trigger is fired immediately or 200 milliseconds after the user stops typing.

## Using in Proc

You can use $properties or $fieldproperties to set or get the property and its value. For more information, see [$properties](properties.md "Return or set the current widget properties of a field.") and [$fieldproperties](fieldproperties.md "Return or set the current widget properties of an instance of a field.").

     $fieldproperties(FLD) = "OnEdit=True"

## Applies To

  * [Edit Box](Edit_box.md "The edit box widget represents a text field and can be used to display and enter data.")

**Related Information**  

[EditDelay](editDelay.md "Determines whether the onEdit extended trigger is fired after a delay of 200 milliseconds, or after every change the user makes to the value of the edit box. By default, it is True which applies a delay.")

onEdit