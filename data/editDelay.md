[📋 Table of Contents](../toc.md)

---

# EditDelay

Determines whether the onEdit extended trigger is fired after a delay of 200 milliseconds, or after every change the user makes to the value of the edit box. By default, it is True which applies a delay.

"EditDelay= True | False"

## Values

  * Truethe onEdit trigger is fired 200 milliseconds after the end-user starts modifying the field content, or after the previous time the trigger was fired.

  * Falsethe onEdit trigger is fired each time the user changes the content of the field in some wayby adding or removing a character, or by pasting and cutting content. 

![Caution icon](../images/caution_icon.jpg)Caution:

If you are using the onEdit trigger to implement incremental search functionality, this can degrade performance because the database is queried after each character is entered.

## Usage

Attribute  |  Value   
---|---  
Physical Property Name  |  EditDelay  
Property Type  |  Boolean  
Dynamic?  |  Yes   
Default  |  False  
Valid Values  |  True | False  
  
## Using in Proc

You can use $properties or $fieldproperties to set or get the property and its value. For more information, see [$properties](properties.md "Return or set the current widget properties of a field.") and [$fieldproperties](fieldproperties.md "Return or set the current widget properties of an instance of a field.").

     $fieldproperties(FLD) = "EditDelay=False"

## Applies To

  * Edit Box

**Related Information**  

OnEdit

onEdit