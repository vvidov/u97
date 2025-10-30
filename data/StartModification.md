[📋 Table of Contents](../toc.md)

---

# Start Modification

Location for handling the processing that should occur whenever a user starts to modifiy a field.

Characteristic | Description  
---|---  
Trigger abbreviation| SMOD  
Default Proc| udefault.xml  
Default action|  If no Proc code is present in this trigger, there is no action.   
Return values|  If $status is less than 0, the terminal beeps and the structure editor discards the data just entered. Focus remains in the field and the Start Modification trigger is activated again if more data is entered (as if this were the first data entered).  If $status is greater than or equal to 0, the data just entered is moved to the field. If this is the first attempted modification to the occurrences (with cautious locking in effect), the Lock trigger is activated after the Start Modification trigger completes.  In a unifield only, if $status is 99, the structure editor discards the character just entered; focus remains in the field. This is often used with $prompt to go to another field (see the example below).   
  
## Trigger Activation

In a unifield, the Start Modification trigger is activated whenever the user first starts to enter new data into the field or to modify existing data in the field. It is not activated by Proc statements that change the value of the field. 

For other widgets, the Start Modification trigger is activated as soon as possible, but the exact timing depends on the widget in question. In all cases, the activation of the Start Modification trigger occurs before the Value Changed or Leave Field trigger. 

## Description

This trigger is often used to ensure that it is currently valid to modify this field. 

![Caution icon](../images/caution_icon.jpg)Caution:

The Start Modification trigger is not intended for I/O operations. Avoid using Proc statements here which cause data modification or I/O operations, where these actions involve the current field or the occurrence to which it belongs (such as  clear/e ). In some circumstances, these can cause Uniface to loop infinitely. 

You can use this trigger to implement model validation, such as making sure that an invoice date cannot be entered before an invoice number. This is shown in the following example: 

    ; trigger: Start Modification (of INV_DATE)
    if (INV_NUMBER = "")
    message "Supply invoice number first!"
    return -1
    endif

When the Start Modification trigger is activated, only the premodification contents of the field are available. The field is only updated with new data when the trigger successfully completes. In unifields only, the character code of the character the user entered, which caused this trigger to be activated, is available in $char. 

In the following example, when the user enters a capital D ($char is "D"), Proc code in the Start Modification trigger puts the structure editor into Zoom mode and inserts a salutation: 

    ; trigger: Start Modification of a unifield
    if ($char = 68) ; "D"
    if (GENDER = "M")
    $1 = "Mr."
    else
    $1 = "Ms."
    endif
    macro "^127^096ear %%$1 %%SURNAME, ^CURSOR_RIGHT"
    endif

## Example: Return Value 99 

Consider a situation where, when a user attempts to enter data beginning with a capital letter into FIELD1, that character should be discarded and input accepted from FIELD2. You might consider using the following Proc code: 

    ; trigger: Start Modification of FIELD1 (unifield)
    if ( $char >= 65 & $char <=90 ) ;A-Z
    $prompt = FIELD2
    return 0
    endif

When a capital letter (A-Z) is entered, this trigger returns with $status set to zero. But, because $char still contains the character that was entered in FIELD1, the Start Modification trigger of FIELD2 is activated. To prevent this from happening, you can use the return value 99 in the Start Modification trigger of FIELD1: 

    ; trigger: Start Modification of FIELD1
    if ( $char >= 65 & $char <=90 ) ;A-Z
    $prompt = FIELD2
    return 99
    endif

![Note icon](../images/note_icon.gif)Note:  A return value of 99 in this trigger should only be used in the situations like the one described above, that is, to discard the pending input when $prompt is used to move to another field. Do not use a return value of 99 to provide the functionality of return -1, but without making the terminal beep. 

**Related Information**  

[Lock](Lock.md "The Lock trigger is the location for the lock statement and associated logic. It is activated for cautious and optimistic locking when modifying or writing a database occurrence.")

[$char](char.md "In a unifield, return the Uniface character code for the key that activated a trigger.")