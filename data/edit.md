[📋 Table of Contents](../toc.md)

---

# edit

Display the component in preparation for user input. 

edit {/modal {/deferred } } | /nonmodal } {/nofocus} | {/menu | /nowander} {LitFieldName} 

## Switches

  * /modalmakes the form instance modal, and displays it, ready for editing. In the Execute trigger, overrides the modality defined by the newinstance statement.

  * /nonmodalmakes the form instance non-modal, and displays it, ready for editing. Overrides the modality defined by the newinstance statement.

  * /nofocusdisplays the form instance but does not give it focus initially. Focus remains with the form instance that was already active, until explicitly changed by the user. Applicable only to non-modal forms. In the Execute trigger, overrides the InitialFocus property defined by the newinstance statement.

  * /deferreddisplays the modal form instance but defers making it editable (starting the structure editor) until the operation containing the edit statement has executed and returned control to the Proc code that invoked the operation.

  * /menuactivates the <Menu> trigger at field, entity, form, or application level (whichever is lowest) when the form appears. Only allowed in Execute trigger.

  * /nowandercursor keys (including next and previous screen) scroll the field contents and cannot be used to leave a field. When the form is used with the GUI driver, the mouse cannot be used to change the location of the cursor and automatic scroll bars are also disabled. Structure editor functions such as ^NEXT_FIELD, ^PREV_FIELD, and so on, work as normal. Only allowed in Execute trigger.

## Parameters

LitFieldNameliteral name of the field in which the cursor should be positioned; do not enclose the name in double quotation marks ("). If omitted or not painted on the form, the cursor is positioned in the first painted field.

## Return Values

Table 1. Values Returned in $status Value  |  Meaning   
---|---  
0  |  Success.   
9  |  The user used ^ACCEPT to leave the form that was started with edit.   
10  |  The user used ^QUIT to leave the form that was started with edit.   
-1  |  The edit statement is not in an Execute trigger or there are no prompt-able fields on the form.   
-16  |  An edit is attempted when in batch mode. Use a test on $batch to avoid this.   
  
Table 2. Values commonly returned by $procerror following edit Value  |  Error constant  |  Meaning   
---|---|---  
-33  |  <UGENERR_BATCH_ONLY> |  Statement not allowed in batch mode. Use a test on $batch to avoid this.   
-1401  |  <UPROCERR_PROMPT> |  Prompted field not valid.   
-1402  |  <UPROCERR_STATEMENT> |  Statement not allowed in this trigger. This can be caused by /menu or /nowander being used in an operation, or using edit in a service.   
-1411  |  <UPROCERR_EDITTWICE> |  An edit statement was encountered when the structure editor was already active. This error also occurs when an activate is performed on a modal form that is already in edit mode and that has an empty Execute trigger (an implicit edit).   
  
## Use

Allowed in the Execute trigger and operations of Forms. 

Allowed without switches or arguments in the Execute trigger of static server pages. In this case, it acts as a webgen followed by a webget, and an HTML document is prepared and sent to the browser. 

## Description

The edit statement is typically used in the Execute trigger to display the form instance and start the structure editor, enabling the user to edit the form. 

![Note icon](../images/note_icon.gif)Note: If the Execute trigger is empty, the edit statement (without switches or argument) is implicitly executed. 

The edit statement is often preceded by other Proc instructions that provide some pre-processing before the form is displayed. For example, the following code retrieves the data before displaying form and positioning the cursor in field NAME:

     ;Execute trigger
    retrieve/e PERSON
    edit NAME.PERSON

The edit statement can also be used in operations . 

## edit in Operations

When using the edit statement in an operation, you should specify the modality using the /modal or /nonmodal switch, and the modality must match the modality of the form. 

Any statements after the edit/modal statement are executed when the structure editor session is terminated. 

Any statements after the edit/nonmodal statement are immediately executed, that is, processing continues while the structure editor is running. 

When edit is used in an operation, as opposed to the Execute trigger, the form instance remains available even after the operation has completed. This means that the structure editor can be started on a form without the need to recreate the form, and also that the form can be displayed as necessary using the show statement. 

If an edit/modal or edit/nonmodal statement is executed while the structure editor is running (that is, $interactive returns 1), an error is returned. 

## edit /nofocus

The edit /nofocus command can be useful when you are working with secondary or popup forms and you don't want to give the non-modal form focus right away. For example, in a quick search feature in which potential search terms are displayed in a popup form as you type, focus needs to stay in the edit box but the popup form only get focus when the user clicks on one of the listed terms.

You can implement the same behavior by setting the InitialFocus property using when you create a from instance using newinstance.

## Example: edit with Parameters 

The following example shows how to use the edit statement in the Execute trigger, using parameter passing to make the form component self-contained: 

     ;trigger _exec
    params
      string CustomerNumber: IN
    endparams
    
      CUST_NBR = CustomerNumber
      retrieve
      message "Selected customer ready for editing."
      edit CUST_NAME
    
    end  ; end trigger

Table 3. History Version |  Change  
---|---  
|   
9.6.04, X401 |  Added /nofocus  

**Related Information**  

newinstance

InitialFocus

Execute