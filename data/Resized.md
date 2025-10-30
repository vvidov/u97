[📋 Table of Contents](../toc.md)

---

# Resized

The extended trigger Resized is fired when the parent form is started, and whenever the widget is resized (which is only possible if the Attach property is set). 

     trigger Resized
    params
       numeric widthPx : in
       numeric heightPx : in
    endparams
    
    ;your code here
    
    end ; Resized
    ; -- end triggers for formcontainer widget

## Parameters

  * widthPxwidth of the widget (without frame) in pixels

  * heightPxheight of the widget (without frame) in pixels

## Available On

  * [Form Container](FormContainer.md "The form container is a field-level widget that contains a non-modal form.")
  * TabEx

## Description

If the parent widget of a contained form is attached to a form border and is resized, it may be necessary to change the contained form as well. For example, if the widget is becomes too small to display the contents of the contained form, you could display a different form.

## Example: Using the Resized Trigger

The following Proc code loads one of two forms in a Form Container, depending on the available width.

     trigger Resized
    params
      numeric widthPx         : in
      numeric heightPx        : in
    endparams
    
      if (widthPx > 300)
        ; Load form with wide layout in this Form Container
        @$fieldname = "CUST_WIDE"
      else
        ; Load form with narrow layout in this Form Container
        @$fieldname = "CUST_NARROW"
      endif
    
    end; Resized