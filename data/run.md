[📋 Table of Contents](../toc.md)

---

# run

Starts the specified form. 

run {/display | /query} FormDefinition{, VerticalPosition, HorizontalPosition{, VerticalSize, HorizontalSize}} 

## Switches

  * /displaydisplay the form as read-only. 

  * /querydisplays the form as retrieve-only; that is, data can be entered into the fields, but only for a retrieve profile.

## Parameters

  * FormDefinitionstring, or field (or indirect reference to a field), variable, or function that evaluates to a string (maximim fo 32 characters) containing the form file specification. If FormDefinition does not include the complete file specification and the form is not located using an assignment, Uniface looks for the requested form in the current directory. 

  * VerticalPosition, HorizontalPosition, VerticalSize and HorizontalSizeposition and size of the form, expressed as integers representing character cells from the upper left corner of the application window

## Return Values

Sets $status to the value returned by the Execute trigger of the form that was started, if that trigger contains a return or exit statement. In this case, $procerror is 0. 

Table 1. Values returned by run in $status . 

The default values returned by run (that is, if no return or exit statement is present) are shown in this table. 

Value  |  Meaning   
---|---  
10  |  The user used ^QUIT to leave the form that was started with run.   
9  |  The user used ^ACCEPT to leave the form that was started with run.   
0  |  The form did not contain an edit or display statement in its Execute trigger.   
<0 | An error occurred. $procerror contains the exact error.   
-1  | FormSpec could not be found, or there is already a form with this name in the form stack.   
-3  |  The form that was started with run is a non-modal form and cannot be started with run. Use newinstance (or activate) instead.   
  
Table 2. Values commonly returned by $procerror following runValue  | Error constant | Meaning  
---|---|---  
-58 | <UACTERR_NO_COMPONENT> | The named component cannot be found. This error is also returned in case a modal form is started using run, and the form is already running.  
-154  |  <UACTERR_INSTANCE_NAME_EXISTS> |  An instance with this name already exists.  This error code is returned, for example, in the following cases: 

  * when a modal form which is already active is activated again
  * when an attempt is made to activate a modal form from a non-modal form

-1106  |  <UPROCERR_COMPONENT> |  The component name provided is not valid; for example, the argument contains an empty string ("").   
  
## Use

Allowed in form components, and in service and report components that are not self-contained.

Also allowed in the Application Execute trigger of startup shells. 

## Description

![Note icon](../images/note_icon.gif)Note: The run command has been superceded by activate, which provides much more functionality and flexiblity than run. 

The run statement loads the form named by FormDefinition and executes the statements in the Execute trigger. After the form has been loaded, the form is known by its name in the Repository, excluding any file specification provided in FormDefinition. For example, in the form is started by the following statement, the function $formname returns the name of the form, 'QRY1': 

    run "c:\t_forms\qry1.frm"

## Restrictions Using run

The activate statement provides the same functionality as run, but provides more possibilities for the component being started. Forms started with run have the following restrictions:

  * They are always modal and, thus, attached

  * They do not offer a callable interface that allows operations to be activated and parameters to be passed

  * They cannot receive messages sent with postmessage.

  * They are not considered form instances; functions such as $componentname and $instancename return the form name, and $instanceparent returns an empty string. 

## Logical Names and OpenVMS

If Uniface is running under OpenVMS, a logical name can be used in FormDefinition; for example: 

    run "MYLOGICAL:myhelp"

Logical names with other operating systems are not supported. 

## Labels with $text

When there are labels painted on the form that are filled with $text, the values of $language and $variation when the run statement is encountered determine the language and library that are used for these labels. If Proc code in the Execute trigger of the form changes the values of these functions, the changes are not reflected in the labels, since the labels are loaded before the Execute trigger is activated. 

You can override this behavior to some extent by selecting the form component property Drop Component from Memory. In this case, the form is not maintained in the form stack; the language and library are reestablished each time the form is loaded. 

## Use of Functions

When referring to a form created with run:

  * $formname returns the name of the form. 

  * $formdb, $formdbmod, and $formmod return various modification statuses associated with the form. 

  * $componentname, $componenttype, $instancechildren, $instancename, and $instanceparent return an empty string ("")

  * $instancedb, $instancedbmod, and $instancemod return -1. These functions are meaningful only in component instances started (explicitly or implicitly) with the newinstance statement. 

## Example: Running a Form 1

The following example runs the form specified in the field FORMNAME: 

    ; trigger Detail
    
    run FORMNAME
    if ($status < 0)
       message "Form named %%FORMNAME%%% not found."
    endif

## Example: Running a Form 2

The following example tries to run the form whose name is contained in the component variable $FORM$. If the form has already been run, the current form exits, returning to $FORM$. 

    run $FORM$
    if ($status = -1)
    ; the form is already running
       exit 0, $FORM$
    endif

## Example: run/query on OpenVMS

The following OpenVMS example runs the form dua0:[77,2]myform : 

    ; trigger Detail
    
    run/query "duaO:[77,2]myform"

**Related Information**  

[activate](activate.md "Starts an operation on a specified component.")