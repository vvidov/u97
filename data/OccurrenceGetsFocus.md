[📋 Table of Contents](../toc.md)

---

# Occurrence Gets Focus

Location for handling the processing that should occur after an occurrence gets focus.

Characteristic |  Description  
---|---  
Trigger abbreviation|  OGF  
Default Proc|  udefault.xml  
Default action|  If no Proc code is present in this trigger, there is no action.   
Return values|  When printing, if $status is less than zero, the occurrence will not be printed. In other cases, the value of $status has no effect on the structure editor.   
  
## Trigger Activation

The Occurrence Gets Focus trigger can be activated in several ways:

  * The user positions the cursor in an occurrence that does not currently have focus, with a mouse click or a structure editor function such as ^NEXT_OCC or ^PREV_FIELD. It is not important whether the field is defined as being part of the database or not, or whether the field is a non-modeled field. 

The trigger is not activated by the user positioning the pointer on white space or background text.

  * During printing

  * By the setocc Proc statement.

This trigger is not activated by Proc statements such as read or delete

## Description

This trigger is often used for data validation and for initializing occurrence data. It is very useful when producing a report. 

If the new occurrence could not be made active, the Occurrence Gets Focus trigger for the current occurrence is reactivated. For example, if the currently active occurrence is the last occurrence in the hitlist, and the ^NEXT_OCC structure editor function is activated, the Occurrence Gets Focus trigger for the current occurrence is reactivated. This also occurs if the Add/Insert Occurrence trigger contains Proc code that cannot create a new occurrence. 

Using setocc causes the Occurrence Gets Focus trigger to be activated once, when the trigger containing the setocc completes. 

The Occurrence Gets Focus should not be used to change the current occurrence, so you should not use Proc instructions that do so, such as setocc, retrieve, or clear. 

![Caution icon](../images/caution_icon.jpg)Caution:

The Occurrence Gets Focus trigger is not intended for I/O operations. Avoid using Proc statements here which cause data modification or I/O operations, if these actions involve the current field or the occurrence to which it belongs (such as clear/e). In some circumstances, these can cause Uniface to loop infinitely. 

## Example: Preventing an Occurrence From Being Printed

To prevent an occurrence being printed, you must use the Occurrence Gets Focus trigger. The Leave Printed Occurrence trigger cannot be used in this case, because it is activated after the occurrence has been printed. For example:

     ; trigger: Occurrence Gets Focus
    ; entity : INVOICE
    if (INVAMOUNT = 0) ;dont print this occurrence
       return -1
    endif

## Example: Highlighting the Current Occurrence

In the following example, Proc code is used to highlight the current occurrence. Usually, the curoccvideo instruction makes this kind of code unnecessary, but the example still illustrates how the Occurrence Gets Focus trigger can be used. 

The form has definitions for component variables $ATTR$, $OCC_NUM$, $OCC_NUM2$, and $START_PROC$. 

The Execute trigger of the form contains the following Proc code. This ensures that the initial underlining of the first occurrence is done correctly: 

     ; trigger: Execute
    $START_PROC$ = 1
    retrieve
    edit/nowander

The Occurrence Gets Focus trigger for the entity to be highlighted contains the following code: 

     ; trigger: Occurrence Gets Focus
    if ($START_PROC$ = 1) ;first time this trigger used
      $ATTR$ = "und" ;set properties 
      call SET_VIDEO ;call Proc to set all fields
      $START_PROC$ = 0 ;make sure this "if" not used again
      $OCC_NUM$ = $curocc ;save current occurrence
      return 0 ;return
    endif
    if ($OCC_NUM$ != $curocc) ;new occurrence
      if ($OCC_NUM2$ != $curocc)
        $ATTR$ = "und"
        call SET_VIDEO
        $OCC_NUM2$ = $curocc ;save current occurrence
        setocc $entname,$OCC_NUM$ ;set to previous occurrence
                                 ;to allow resetting of properties
      endif
    else
      if ($OCC_NUM2$ != $curocc)
        $OCC_NUM$ = $OCC_NUM2$ ;old occurrence
        $ATTR$ = "def"
        call SET_VIDEO
        setocc $entname,$OCC_NUM2$ ;setocc to new occurrence
       endif
    endif
    done ; end this trigger

The Local Proc Modules trigger for the form contains the following module: 

     ; Use: Set video for all the fields in the entity
    entry SET_VIDEO
    fieldvideo V_NUM, $ATTR$ ;set to value in $ATTR$
    fieldvideo V_START, $ATTR$
    fieldvideo V_END, $ATTR$
    fieldvideo V_TITLE_1, $ATTR$
    fieldvideo V_TITLE_2, $ATTR$
    done

**Related Information**  

[Add/Insert Occurrence](AddInsertOccurrence.md "For handling a users request to add or insert a new occurrence of the entity in a form.")

[Frame Gets Focus](FrameGetsFocus.md "Location for handling the event of the frame getting focus \(this is usually when the frame is about to be printed\).")

setocc