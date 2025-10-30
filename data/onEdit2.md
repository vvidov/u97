[📋 Table of Contents](../toc.md)

---

# onEdit

Extended trigger for handling changes to the content of an edit box as the user types, when the OnEdit widget property is True. The onEdit trigger is typically used to implement incremental search functionality, in which the retrieved results change as the user enters a search profile

     trigger onEdit
    ; Your code here
    end; onEdit

## Description

The onEdit trigger has no parameters. Unlike most extended triggers, an empty trigger definition is not added to each newly-created edit box field. Instead, you must manually define it yourself. (The edit box is the most commonly-used widget, and this prevents unused code from being added to all these widget definitions.)

The onEdit trigger is applicable to both single-line and multiline edit boxes. In a multiline edit box, the trigger is not fired if the field is empty and the `[Enter]` key is pressed.

## Trigger Activation

The trigger can be fired each time the user changes the content of the field in some wayby adding or removing a character, or by pasting and cutting content, or after a delay of 200 milliseconds. However, the onEdit trigger is not fired if the field is assigned a value in Proc. 

To prevent unnecessary processing, the trigger can be fired only if the OnEdit property is True. The EditDelay property can be used to apply a delay of 200 milliseconds after the user stops entering data. This reduces the frequency of firing the onEdit trigger to improve performance when retrieving data. By default, EditDelay is True.

## Applies To

[Edit Box](Edit_box.md "The edit box widget represents a text field and can be used to display and enter data.")

## Example: Incremental Searching

The following example shows how you can implement a simple form of incremental searching. The form contains two entitiesCUSTOMER and CUSTOMER_FILTER. The following onEdit trigger is implemented on the NAME.CUSTOMER_FILTER field:

     trigger onEdit
      variables
    		  string vSearchProfile
      endvariables
    
      clear/e "CUSTOMER"       ![Reference to callout number 1](../images/zzCallout1.png)                  
      vSearchProfile = "%%NAME.CUSTOMER_FILTER%%%*"  ![Reference to callout number 2](../images/zzCallout2.png)
      NAME.CUSTOMER = $uppercase(vSearchProfile) ![Reference to callout number 3](../images/zzCallout3.png)
      retrieve/e "CUSTOMER"    ![Reference to callout number 4](../images/zzCallout4.png)
    end; onEdit trigger

![Callout number 1](../images/zzCallout1.png)|  Clear the CUSTOMER entity.  
---|---  
![Callout number 2](../images/zzCallout2.png)|  Create a search profile using the value of the NAME.CUSTOMER_FILTER field.  
![Callout number 3](../images/zzCallout3.png)|  Assign the search profile to the field to be searched (converting it to uppercase).  
![Callout number 4](../images/zzCallout4.png)|  Retrieve the CUSTOMER occurrences that match the search profile.   

**Related Information**  

[OnEdit](enableOnEdit.md "Determines whether the OnEdit extended trigger is fired for this widget. By default, it is False.")

[EditDelay](editDelay.md "Determines whether the onEdit extended trigger is fired after a delay of 200 milliseconds, or after every change the user makes to the value of the edit box. By default, it is True which applies a delay.")