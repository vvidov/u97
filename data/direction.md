[📋 Table of Contents](../toc.md)

---

# $direction

Return the structure editor mode (Next or Previous). 

$direction

## Return Values

Value  |  Meaning   
---|---  
0  | Structure editor is in Next mode  
1  | Structure editor is in Previous mode  
  
## Use

Allowed in form components (and in service, session service, entity service, and report components that are not self-contained). 

## Description

The function $direction returns the structure editor mode. This mode is reset to Next by the following structure editor functions: 

  * ^DETAIL 

  * ^FRAME 

  * ^HELP 

  * ^KEY_HELP 

  * ^MENU 

  * ^MESSAGE 

  * ^NEXT 

  * ^PRINT 

  * ^PULLDOWN 

  * ^RULER 

Proc code in the corresponding triggers should not rely on the value of $direction, because it is always 0 (Next). 

It is usually preferable to use the Next Field or <Previous Field> triggers rather than the $direction function. 

**Related Information**  

compare

$next

$previous

$rettype