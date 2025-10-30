[📋 Table of Contents](../toc.md)

---

# Frame Gets Focus

Location for handling the event of the frame getting focus (this is usually when the frame is about to be printed). 

Characteristic | Description  
---|---  
Trigger abbreviation| OGF ![Note icon](../images/note_icon.gif)Note:  The OGF abbreviation appears in the Debugger because it considers this to be an occurrence of the header, trailer, or break frame.   
Default Proc| udefault.xml  
Default action|  If no Proc code is present in this trigger, there is no action.   
Return values| The value of $status has no effect on the structure editor.   
  
## Trigger Activation

The Frame Gets Focus trigger is activated when a header, trailer, or break frame is about to be printed (in report and server page components) or displayed (in form and report components). 

## Description

This trigger is used to perform actions before the frame is displayed. You can use the Frame Gets Focus trigger for:

  * Accumulating values in subtotal and total fields further down in the print process.

  * Calculating and copying values into fields in break frames. 

For example, in a trailer frame, you might increment the page number variable, or in a break frame, you might increment running totals. In trailer frames, it can be used to print the page number. 

Filling fields in a header frame on the basis of the calculated values on the rest of the page might not always be possible, because the data concerned has not become active. If it is important to do this, use the selectdb Proc statement.

The Frame Gets Focus trigger of a header frame should not be used to assign data to fields on the form. This is because Uniface activates the Frame Gets Focus trigger after the first occurrence has been fetched and is ready to print. 

    ; trigger: Frame Gets Focus
    ; frame : TRAILER
    PAGE.TRAILER = $page

**Related Information**  

Occurrence Gets Focus