[📋 Table of Contents](../toc.md)

---

# $fieldendmod

Return the modification status of a field when the field is exited. 

$fieldendmod

## Return Values

Value  |  Meaning   
---|---  
0  |  field has not been modified  
1 | field has been modified or if $fieldendmod has been set for the current field.  
  
## Use

Allowed only in the Leave Field trigger of form components, . 

## Description

The $fieldendmod indicates whether the user has modified data in the field. It is set to 0 in the following circumstances:

  * When the user enters the field. 

  * By resetting the $fieldcheck function. 

  * When data of a field is modified in Proc.

  * Each time a component is restarted (except when the component has Keep Data in Memory clicked _on_).

  * By the following Proc statements

    * clear

    * erase

    * release

    * reload

    * retrieve

    * store

In contrast, the function $fieldmod indicates whether data has been modified during its lifetime in the component. For example, if the user modifies a field and leaves it, $fieldendmod is 1 (in the Leave Field trigger); $fieldmod is also 1. If the user then returns to the field and leaves it again without changing it, $fieldendmod is 0, while $fieldmod remains 1. 

The following example checks the value of $fieldendmod , then checks to make sure that the value of the field is less than 120: 

    ; trigger: Leave Field (of field AGE)
    
    if ($fieldendmod = 1)
       if (AGE >= 120)
          message "That is far too old!"
          return -1
       endif
    endif

**Related Information**  

[$fieldcheck](fieldcheck.md "Return or set the requirement for field checking.")

$occmod

Leave Field