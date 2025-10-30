[📋 Table of Contents](../toc.md)

---

# $selblk

Return or set the contents of the select buffer. 

$selblk

$selblk = String

## Parameters

Stringexpression that evaluates to a String value. The new data overwrites any previous contents of the buffer. 

## Return Values

The function $selblk returns the current contents of the structure editor select buffer. 

## Use

Allowed in form components, and in service and report components that are not self-contained.

## Description

$selblk accesses the current contents of the save and remove buffer of the structure editor. This buffer contains text that can be accessed using structure editor functions. 

Data is moved from a field to $selblk by the following structure editor functions: 

  * ^REM_SELECT 

  * ^REM_FIELD 

  * ^SAVE 

Data is moved from $selblk to a field by the following structure editor functions: 

  * ^INS_SELECT 

  * ^INS_FIELD 

Whenever data is sent or assigned to $selblk, the new data overwrites any previous contents of the buffer. 

In the Debugger, $selblk can be accessed directly or as variable $102. 

$selblk can be either a source or target of an assignment statement, as shown in the following example: 

    ; copies the contents of the select buffer into $1
    $1 = $selblk
    
    ; assign contents of field1 to select buffer
    $selblk = field1

## Example: Copying Contents of Message Frame to Time-Stamped File

The following example uses the macro statement to copy the contents of the message frame into $selblk. The contents of $selblk are then dumped to a time-stamped file. The Proc code to do this is in a single form, which can be run at any time during the application, or once the application has ended. 

This approach ensures that the structure editor is always activated, and that the functions stored in the keyboard input buffer by the macro statement are never ignored. The form contains a single dummy field; this is all that is required for a successful edit session. The form uses component variables, so the form can be used without fear of overwriting general variables ($1-$99). 

    ; Execute trigger
    : Start structure editor
    edit DUMMY_FIELD
    
    ; Occurrence Gets Focus trigger
    ; note the space at the end of the macro
    ; string. This ensures that the Start Modification
    ; trigger is activated
    macro "^MESSAGE^SELECT^TEXT^SAVE^ACCEPT "
    
    ; Start Modification trigger (of DUMMY_FIELD)
    $TIME_NOW$ = $clock
    $MINUTES$ = $TIME_NOW$[n]
    $SECONDS$ = $TIME_NOW$[s]
    $HOURS$ = $TIME_NOW$[H]
    filedump $selblk,"MF%%$HOURS$_%%$minutes$.%%$SECONDS$"
    exit (1)

**Related Information**  

macro