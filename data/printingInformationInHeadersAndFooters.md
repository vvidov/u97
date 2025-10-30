[📋 Table of Contents](../toc.md)

---

# Printing Headers, Footers, and Inline Headers

You can use header, trailer, and break frames to print titles, column headings, date and time, page numbers, subtotals and totals, or to suppress printing.

Header, trailer and break frames can contain labels to provide fixed text, and non-database fields to which you assign data from variables or occurrence source fields. This enables you to create typical report headers such as: 

    |----------------------------------------------------------------------------|
    | Date: 10 June, 2009           Invoices for Customer: CUSTOMER      Page: 6 |
    |----------------------------------------------------------------------------|

where the date and page number are provided by Proc functions and the customer name is the customer name from the current occurrence.

The following sections illustrate typical uses of header, trailer, and break frames. For more information, see [Defining Header, Trailer, and Break Frames](DefiningHeadersAndTrailersForPrinting.md "To add information at the top and the bottom of printed page, define a header frame and a trailer frame in a Report or Form used for printing. To conditionally include information in a report, define break frames.").

## Inserting Page Numbers

Uniface does not automatically produce page numbers because there are too many different design considerations to be taken into account. For example: 

  * The first page of a report might not be numbered. 

  * You may only want to number even (or odd) pages.

  * You may require extensions to the page number (for example, a department number or name). 

Use the $page Proc function in the Frame Gets Focus trigger to generate page numbers. 

     ; trigger: Frame Gets Focus
    ; frame : HEADER
    PAGE.HEADER = $page

## Inserting Inline Headers with Break Frames

You can use inline headers for many kinds of text, such as column titles, warnings about entities with no occurrences, standard text that you want to insert in your report, or language variations of your report. 

You can use labels in entities and named frames for text, but using break frames enables you to determine the conditions when the text should be displayed.

Draw the break frame exactly as you would like it to be printed. Use the printbreak statement to print the break frame at the point where it should appear. The printbreak statement is allowed only in the Occurrence Gets Focus trigger and the Leave Printed Occurrence trigger.

## Avoiding Unnecessary Repetition

If you know that the same data is going to appear in multiple occurrences of an entity you can significantly improve the clarity and legibility of your report by printing such data only once, when the value changes. Use a break frame for this. 

For example, to print an invoice date only when it changes:

  1. Draw a field in a break frame and load the invoice date into it. 
         
         ; trigger: Frame Gets Focus
         ; frame : FIXEDTEXT
         DATE.FIXEDTEXT = INVDATE.INVOICE

  2. Print the break frame only when the invoice date changes. Enter the following Proc code in the Occurrence Gets Focus trigger of the INVOICE entity (for example): 
         
         ; trigger: Occurrence Gets Focus
         ; entity : INVOICE
         compare/previous (DATE) from "INVOICE" ;check if date of previous
                                                ;invoice is different
         if ($result != 1)                      ;previous date is different, or
                                                ;no previous invoice
            if ($curocc(INVOICE) > 1)           ;and if this is not the first invoice
              eject                             ;force page break for new invoice date
            endif
            printbreak "FIXEDTEXT"              ;print break frame FIXEDTEXT for
                                                ;column titles and invoice date
         endif

## Maintaining Running Totals

You can print running totals based on values in printed data. To do so you need to create a field in the desired frame and initialize or reset its value with a calculated value from a variable or non-database field. 

If you are using global variables or general variables ($1 through $99) and they should be empty before you print your report, set these variables to 0 in the Execute trigger of the component. 

Depending on the sort of calculation you are performing (day totals, page totals, grand totals, and so on) you may need to reset the field in the frame to zero in the course of running the component, regardless of the type of variable you are using. Use the Occurrence Gets Focus and Leave Printed Occurrence triggers to add each source value to the destination and (if relevant) for resetting the destination to zero.

Use the Frame Gets Focus trigger for loading values from a temporary destination (such as a variable) into a field in a break frame.

## Example: Printing Totals and Subtotals

Given an outer entity of CUSTOMER and an inner entity of INVOICE, print a subtotal of all invoices for the day each time the date changes:

  1. Draw a break frame named DAILY_BREAK to print the total amount of all invoices for the customer for a month. Inside the frame, draw a non-modeled field SUBTOTAL with the same layout and interface definitions as the source field AMOUNT.INVOICE.

  2. In the Occurrence Gets Focus trigger of the outer entity CUSTOMER, reset the counter by clearing the field in the break frame. 
         
         ; trigger: Occurrence Gets Focus
         ; entity : CUSTOMER
         SUBTOTAL.DAILY_BREAK = ""

  3. In the Occurrence Gets Focus trigger of the inner entity INVOICE, add the source value (AMOUNT) to the value in the break frame field SUBTOTAL.MONTH_BREAK for each occurrence of the inner entity. 
         
         ; trigger: Occurrence Gets Focus
         ; entity : INVOICE
         SUBTOTAL.DAILY_BREAK = SUBTOTAL.DAILY_BREAK + AMOUNT.INVOICE

![Note icon](../images/note_icon.gif)Note: If you wanted to calculate the total of all invoices for the customer, you would use the Leave Printed Occurrence trigger.

  4. Define the condition when the break frame should be printed (in this case, the change of invoice date) and use the printbreak command to print the break frame. If necessary, reset the field after the break frame is printed.
         
         ; trigger: Leave Printed Occurrence
         ; entity : INVOICE
         compare/next (DATE) from "INVOICE"    ;check if the date of the next
                                               ;invoice is different
         if ($result != 1)                     ;if the next date is different or
                                               ;there is no next invoice
            printbreak "DAILY_BREAK"           ;print the break frame MONTH_BREAK
            SUBTOTAL.DAILY_BREAK = ""
         endif

**Related Information**  

[Defining Header, Trailer, and Break Frames](DefiningHeadersAndTrailersForPrinting.md "To add information at the top and the bottom of printed page, define a header frame and a trailer frame in a Report or Form used for printing. To conditionally include information in a report, define break frames.")