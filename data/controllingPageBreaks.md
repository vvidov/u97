[📋 Table of Contents](../toc.md)

---

# Controlling Page Breaks

A page break is the point at which Uniface inserts a trailer frame (if drawn), issues an eject instruction, and continues printing on the following page. 

By default, Uniface inserts page breaks at the point where the page stops, as defined in the page length definitions in the print job model. This can result in blocks of information that should remain together being incorrectly split up and printed on two pages due to lack of space on a page. You may also want to control the position of page breaks based on the data, for example, inserting a page break when the value of a specified field changes between occurrences. (In this case, the sort order of the retrieved data may be important!)

To control page breaks, you can:

  * Use print properties to protect an occurrence or frame from being split

  * Use skip and eject to set page breaks in Proc. 

  * Test for data changes between occurrences to insert conditional page breaks

## Page Break Properties

You can prevent this situation by setting the print properties of an entity or frame to protect it. To view or set these properties, right-click an entity or frame and choose Printing. 

The page break properties are:

  * No Page Break Restrictionsissues an eject at the end of the page. This is the default.

  * Print Frame on Same Pageissues an eject before the frame if there is not enough room on the current page to print it. This is valid for entities, named area frames, and break frames. For example, you may want to print a break frame which contains too much text to fit on the remainder of your page. If the break frame is protected, Uniface issues an eject before printing it. 

  * Print Occurrence on Same Pageissues an eject before the occurrence if there is not enough room on the current page to print it. 

![Note icon](../images/note_icon.gif)Note: Uniface does not take expansion of field or entity frames into consideration with this form of protection. Use the $lines Proc function to protect occurrences or frames if expansion can occur.

## Controlling Page Breaks in Proc

The skip and eject Proc statements tell the printer to skip a specified number of lines, or start a new page before printing an occurrence. Uniface automatically handles formatting header and trailer frames, if they have been defined.

You should use these statements in the following triggers: 

  * Occurrence Gets Focus

  * Leave Printed Occurrence

  * Frame Gets Focus

## Example: Printing Each Occurrence on a Separate Page

To print each occurrence of an outer entity on a separate page, use the eject statement in the Occurrence Gets Focus or Leave Printed Occurrence trigger of the outer entity. The trigger you use depends on whether you prefer to insert the page break at the beginning or end of each occurrence. For example

    ; trigger: Occurrence Gets Focus
    ; entity: CUSTOMER
    eject

If you want the first page to be empty, make the skip statement the first statement. Uniface ignores the eject statement on an empty page, so the first occurrence still appears on page one, provided that the outer entity is positioned so that the top left corner is in the first position of the first line under the header frame (if defined).

## Example: Data-Driven Page Breaks

In many cases, you may want to insert a page break based on the values of the data in the report. For example, to force a page break before each occurrence where the invoice date changes, you need compare occurrences. 

![Note icon](../images/note_icon.gif)Note:  If you are printing by date, be sure to retrieve the occurrences in date order also using the Read trigger of the entity concerned.

    ; trigger: Read
    ; entity : INVOICE
    read order by "INVDATE"

And: 

    ; trigger: Leave Printed Occurrence
    ; entity : INVOICE
    compare/next (INVDATE) from "INVOICE" ;compare date of next invoice
    if ($result = 0) ;if next date does not match
     eject ;force a page break
    endif

Alternatively, you can test for the next occurrence in the Leave Printed Occurrence trigger: 

    ; trigger: Leave Printed Occurrence
    ; entity : INVOICE
    if (INVDATE.INVOICE != $next(INVDATE.INVOICE))
      eject
    endif

**Related Information**  

Triggers for Printing

Proc for Printing and Reports

Selecting and Sorting Data for Printing