[📋 Table of Contents](../toc.md)

---

# $FORM_TITLE

Assign form title properties in character mode. 

$FORM_TITLE {=} TRUE | FALSE | BORDER{, VideoAttributes} 

## Arguments

  * TRUEform titles always appear. 

  * FALSEform titles do not appear. 

  * BORDERform titles appear only on forms that have a border. 

  * VideoAttributesone or more video attribute codes, as described in Video Attributes. When combining video attributes, separate them with commas and enclose them in parentheses

## Defaults

Assignment file: | client assignment files   
---|---  
Section: | [SETTINGS]  
Default value: | None  
  
## Description

$FORM_TITLE determines when a form title appears in character mode, and the video attributes for the title when it does appear. $FORM_TITLE is effective only when $GUI=$CHR. 

For a form without borders, when $FORM_TITLE is TRUE: 

  * If the form starts at line 0, it moves down one line to make room for the line on which the form title is displayed. 

  * If the form does not start at line 0 of the form area, the form title is displayed in the line above the form, obscuring a line of the underlying form. 

For a form with borders, when $FORM_TITLE is is TRUE or BORDER, the form title appears centered over the top border line. 

In either case, if the value of the Proc function $formtitle is empty, no form title is displayed. Whenever a form title is displayed, it appears between square brackets [ ]. 

## Example: $FORM_TITLE

    $FORM_TITLE = TRUE,(BRI,INV)

To make the form title appear on bordered forms with white letters on a blue background, determine the color number by adding 56 (white foreground) and 1 (blue background): 

    $FORM_TITLE BORDER,COL=57

**Related Information**  

Video Attributes

[$formtitle](formtitle.md "Return or set the window title bar of a form.")