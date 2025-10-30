[📋 Table of Contents](../toc.md)

---

# show

Display or refresh a form component, synchronizing the display and updating field and property values. 

show

## Return Values

Table 1. Values Commonly Returned in $procerror Following show Value  |  Error constant  |  Meaning   
---|---|---  
-1402 |  <UPROCERR_STATEMENT> |  show used in service component.  
  
## Use

Allowed only in form components. 

## Description

The show statement displays a form component. All current field values are displayed and current property values are applied (with the exception of entity properties that refer to the current occurrence). No triggers are fired. 

Unlike the edit and display statements, which wait for user input, code execution continues after the show statement, without waiting for user input. 

## Example: Redisplaying Values as They are Updated 

The following example shows the show statement being used to redisplay values in a form as they are updated (that is, while processing continues): 

     entry CountDown()
    variables
       numeric j
    endvariables
    
    MyField.MyEnt = 10
    while (MyField.MyEnt > 0)
       show
       j = 10000
       while (j>0)
          j = j - 1
       endwhile
       MyField.MyEnt = MyField.MyEnt - 1
    endwhile

**Related Information**  

[edit](edit.md "Display the component in preparation for user input.")

[$editmode](editmode.md "Return or set the edit mode of a form component.")

[$interactive](interactive.md "Return a status indicating whether the current form component is in interactive state.")