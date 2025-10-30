[📋 Table of Contents](../toc.md)

---

# callfieldtrigger

Explicitly calls a Detail, Help, Menu, or an extended trigger on a field.

callfieldtrigger TriggerName, FieldName

## Parameters

  * TriggerNamedetail, help, menu, or the name of an extended field-level trigger that has no parameters. 

  * FieldNamefield of the trigger to be called

## Return Values

Table 1. Values Returned by calltrigger in $status Value |   
---|---  
>=0 |  Success. Value returned by the trigger.  
<0 |  An error occurred. $procerror contains the exact error.   
  
Table 2. Values of $procerror Commonly Returned by calltrigger Value |  Error Constant |  Meaning  
---|---|---  
-1101 |  PROCERR_FIELD |  Specified field does not exist  
-1120  |  PROCERROR_OPERATION |  Specified extended trigger does not exist on field level or on entity level  
-1123 |  PROCERR_NPARAMETERS |  Specified extended trigger has one or more parameters   
  
## Use

Allowed in all Uniface component types.

## Description

The callfieldtrigger statement explicitly calls the named trigger for the specified field. Only triggers that have no implicit processing can be called.

If the trigger is not defined at field level, the callfieldtrigger statement falls back to the same trigger on entity level. For the Menu trigger, it can also fall back to the component-level trigger. 

For some DSP widgets it is possible for the user to trigger an event, such as onclick, ondblclick, onblur, and so on. DSP widgets can use these to a call a trigger on the field to which the widget is bound. 

Table 3. History Version |  Change  
---|---  
9.4.01 |  Introduced  

**Related Information**  

Triggers in Dynamic Server Pages