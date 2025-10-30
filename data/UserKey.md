[📋 Table of Contents](../toc.md)

---

# User Key (Application)

Application-level trigger for handling the processing that should occur after a user-defined key is activated. 

Characteristic |  Description  
---|---  
Trigger abbreviation|  UKYA  
Default Proc|  udefault.xml  
Default action|  If no Proc code is present in this trigger, there is no action.   
Return values|  The value of $status has no effect on the structure editor. A negative value causes the terminal to beep.   
  
## Trigger Activation

The application-level User Key trigger is activated when Uniface encounters a ^USER_KEY sequence (as defined in the keyboard translation table) and one of the following conditions is met: 

  * The component-level User Key trigger is empty. 

  * The Proc code in the component-level User Key trigger returns a value that is greater than or equal to 0 but not 99. 

The User Key trigger is not activated if the structure editor is not available, for example if it is waiting for a response to an askmess, if there is a menu active, if the Toolbar is showing, and so on. 

## Description

This trigger is used to define the processing associated with user-defined key sequences. The identification character for this user key sequence (from the ^USER_KEY definition in the keyboard translation table) is available in $char. All characters between the identification character and the terminator code defined for the user key are stored in $result, provided that no more than 61 characters are entered. Characters after the sixty-first character are ignored until the defined terminator character sequence is encountered. 

**Related Information**  

[User Key Definitions](Defining_user_keys.md)

[User Key (Component)](UserKey2.md "Component-level trigger for handling the processing that should occur after a user-defined key is activated.")

[$char](char.md "In a unifield, return the Uniface character code for the key that activated a trigger.")

[$result](result.md "Return the result of certain Proc statements and tree widget events.")