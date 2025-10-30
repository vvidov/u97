[📋 Table of Contents](../toc.md)

---

# $runmode

Return an indication of how the form was started. 

$runmode

## Return Values

Table 1. Values returned by $runmodeValue  |  Meaning   
---|---  
0  |  The form can be used for all I/O purposes. _All_ of these conditions are met: 

  * The form became active with an edit statement.1
  * The form is not a Limited form. 
  * The form was started by one of these methods: 
    * With a run statement used without a /display or /query switch. 
    * With a newinstance statement used with the component instance properties DISPLAY=FALSE and QUERY=FALSE. 
    * With an activate statement (resulting in an implicit newinstance). 

1  |  The form can be used only for query purposes. _All_ of these conditions are met: 

  * The form became active with an edit statement.1
  * The form is a Limited form or the form was started by one of these methods: 
    * With a run/query statement. 
    * With a newinstance statement used with the component instance property QUERY=TRUE. 

2  |  The form is display-only. _One_ of these conditions is met: 

  * The form was started with a run/display statement. 
  * The form was started with a newinstance statement used with the component instance property DISPLAY=TRUE. 
  * The form became active with a display statement. 

## Use

Allowed in form components, and in service and report components that are not self-contained.

## Description

The $runmode function returns a value that indicates how the form was started. This also indicates how the form can be used to affect data. 

In this example, $runmode is used to inform the user as to whether the form is editable or read-only. 

    ; Execute trigger
    
    selectcase $runmode
       case 0
       message/info "This form is editable"
    elsecase
       message/info "This form is not editable"
       endselectcase
    edit

**Related Information**  

[display](display.md "Presents the form on the screen as display-only.")

edit

run

____________________

1|  When the Execute trigger is empty, Uniface behaves as if an edit statement were present.   
---|---