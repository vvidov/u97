[📋 Table of Contents](../toc.md)

---

# $char

In a unifield, return the Uniface character code for the key that activated a trigger. 

$char

## Return Values

  * Code for the character or function chosen by the user which activated a trigger. 

  * In the User Key trigger, $char contains the ^USER_KEY identifier character code. 

## Use

Allowed in form components (and in service, session service, entity service, and report components that are not self-contained). 

## Description

In a unifield, the function $char returns the last Uniface character or function (in decimal format) which activated a trigger. It is most commonly used with the Start Modification and User Key triggers, but can be used with all triggers. 

![Note icon](../images/note_icon.gif)Note:  The function $char is available only in unifields. Its value in another widget cannot be predicted. 

In the following example, Proc code in the Start Modification trigger checks $char to see if the user entered the letter 'Y' into the field. If that was the modification, the Proc module ends and the user can continue. If the user entered any other letter, the code sets $status to -1, causing the modification to be discarded. 

    ; trigger: Start Modification
    if (($char = 89) | ($char = 121))
    return
    else
    message "This field may only be set to Y!"
    return (-1)
    endif

The kind of value checking shown in the previous example can also be achieved by using a declarative entry format for the field, for example, ENT(y) . However, entry formats are only checked when the user leaves the field. The Start Modification trigger is activated the moment the user enters data. Proc code in this trigger can only check the first character the user has entered, so it cannot be used to enforce an entry format of ENT((yes)(no)). 

The following example puts the structure editor into Zoom mode and inserts a salutation when the user enters a capital D ($char="D" ): 

    ; trigger: Start Modification
    if ($char = 68) ; "D"
    if (GENDER = "M")
    $1 = "Mr."
    else
    $1 = "Ms."
    endif
    macro "^127^096ear %%$1 %%SURNAME, ^CURSOR_RIGHT"
    endif

**Related Information**  

macro

User Key (Application)

User Key (Component)