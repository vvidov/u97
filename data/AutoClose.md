[📋 Table of Contents](../toc.md)

---

# Auto Close

Property of a popup form instance that determines what happens when it loses input focus. It may be automatically closed and the Quit or Accept trigger fired, or it may stay open and be explicitly closed.

AutoClose= Quit | Accept | True | False

Table 1. Valid Values Value |  Description   
---|---  
Quit (or True |  The Quit trigger is fired and the popup form is automatically closed. This trigger is typically used to close the form without storing unsaved changes. For more information, see Quit.   
Accept |  The Accept trigger is fired and the popup form is automatically closed. This trigger is typically used to validate and store unsaved changes. For more information, see [Accept](Accept.md "Proc code for handling the processing that should occur during an Accept request.").  
False |  The popup form does not close automatically; it must be explicitly closed.  In this case, ensure that user can close the form in some way, for example, using a command button or programming the Form Loses Focus trigger.   
  
## Description

The Auto Close property is applicable only if the Window Type is Popup. 

When set to True, Quit or Accept, the specified trigger is fired if either of the following occurs:

  * The popup form's anchor field loses input focus.

  * The popup form is in a cascading chain of popup forms and it loses focus to a popup form higher in the chain. In this case all popup forms below the form with focus are closed.

The popup form does _not_ close if it activates a child popup form, which then gets focus.

Popup forms are often used in situations where you want to display or gather a limited amount of data (for example, in a ribbon bar or super tooltip). 

Setting AutoClose=Accept make it possible to use multi-line widgets in which the `[Enter]` key is used to insert a new line, instead of activating the Accept trigger.

Popup forms can be used to create a type of popup menu, in which one popup form can activate another. In this case, the parent does not close when the child popup form gets focus. However when a popup form that is higher in the chain gets focus, all popup windows below the form with focus are closed.

![Note icon](../images/note_icon.gif)Note: If the AsynchGui initialization setting is 2 (Flush), it is not possible to activate a popup form that has its Auto Close property set to Quit.

## Example: Setting Auto Close in Proc

The following code displays a popup form with a title bar and close button.

     ;DETAIL trigger of FLD1
    newinstance DETAIL_FRM, "Details", "windowtype=popup;caption=true;close=true;autoclose=false;InheritWinProps=false"
    activate "Details"

## Applies To

Popup Window