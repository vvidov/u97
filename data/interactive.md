[📋 Table of Contents](../toc.md)

---

# $interactive

Return a status indicating whether the current form component is in interactive state. 

$interactive

## Return Values

Table 1. Values returned in $interactive Value  |  Meaning   
---|---  
0  | Form component is not in an interactive state.   
1 |  Form component is in an interactive state.   
2  | User interface of the form component is starting (an edit/deferred statement has just been executed).   
  
## Use

Allowed in form components. 

## Description

The $interactive function allows you to test whether the current form component is in interactive state. Interactive state is started with either edit/modal or edit/nonmodal. It is terminated by executing either the Accept or Quit trigger. 

## Example: Starting an Edit session if Application is not in Interactive Mode 

The following example shows how to start an edit session only if the application is not already in interactive mode: 

    operation editCustomer
    ;- do an edit only if not already in interactive mode -
    
    if ( !$interactive )
       edit/nonmodal
    endif
    end

**Related Information**  

edit

[$editmode](editmode.md "Return or set the edit mode of a form component.")