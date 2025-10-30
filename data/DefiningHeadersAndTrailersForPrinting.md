[📋 Table of Contents](../toc.md)

---

# Defining Header, Trailer, and Break Frames

To add information at the top and the bottom of printed page, define a header frame and a trailer frame in a Report or Form used for printing. To conditionally include information in a report, define break frames.

For example, you can print front or back pages, totals, or suppress printing if an entity has no occurrences. 

To define frames for printing:

  1. Create a report component or print form and define its data structure. For more information, see [Constructing Forms and Reports](definingFormsAndReports.md "Forms and resports are presentation components used in client/server applications.").

  2. Click the Print Menu icon on the tool palette and choose Insert Header.  Insert Trailer, or Insert Break.

A frame is automatically inserted in the appropriate position on the component. You can only insert one header and one trailer, but you can insert multiple break frames to handle different conditions. 

  3. Define the layout and content of each frame, including the dimensions, labels, fields. 

You can only insert non-modeled fields in these frames.

     * Ensure that any field is large enough to display the data it contains.

     * If you draw a multi-line field, ensure that the frame width is greater than 9 characters.

  4. For each frame, enter code to assign values to its non-modeled fields. Depending on the information and the layout of the component, you can use the following triggers.

     * Frame Gets Focus

     * Occurrence Gets Focus

     * Leave Printed Occurrence

For example, you can use the Frame Gets Focus trigger to assign values from variables or Proc functions:
    
    ; trigger: Frame Gets Focus
    ; frame:   TRAILER
    PAGE.TRAILER = $page

You cannot use the Occurrence Gets Focus trigger to assign data from fields in other frames. If you want to do this, assign the data to a variable, and load the data from the variable into the relevant frame, using its appropriate trigger.
    
    ; trigger: Occurrence Gets Focus
    ; entity : CUSTOMER
    $NAME$ = NAME.CUSTOMER ;store customer name in $NAME$

  5. To print the break frames, use the printbreak statement in the Occurrence Gets Focus or Leave Printed Occurrence triggers.

For example, to start a new page and print a break frame (BREAK_TEXT) only when the invoice date changes, enter the following Proc code in the Occurrence Gets Focus trigger of the INVOICE entity (for example): 
         
         ; trigger: Occurrence Gets Focus
         ; entity : INVOICE
         compare/previous (INVDATE) from "INVOICE" ;check if date of previous
                                                   ;invoice is different
         if ($result != 1)                         ;previous date is different, or
                                                   ;no previous invoice
            if ($curocc(INVOICE) > 1)              ;and if this is not the first invoice
              eject                                ;force page break for new invoice date
            endif
            printbreak "BREAK_TEXT"                ;print break frame FIXEDTEXT for
                                                   ;column titles and invoice date
         endif

In a report about customers and invoices, print the name of the current customer in the header of all pages following the first instance of that customer in the report, and a print column titles for the invoice data. 

  1. Draw header frame and a field in the header frame, andif you wantsome text next to it to describe the contents of the field; for example, you could use the text `Invoice report for`. 

  2. In the Occurrence Gets Focus trigger of the CUSTOMER entity, which assigns data to a variable:
         
         ; trigger: Occurrence Gets Focus
         ; entity : CUSTOMER
         $NAME$ = NAME.CUSTOMER ;store customer name in $NAME$

  3. To prevent the name being carried over for the next occurrence of the CUSTOMER entity (because the next occurrence will have a different name), enter Proc code in the Leave Printed Occurrence trigger of the entity to clear the variable:

         ; trigger: Leave Printed Occurrence
         ; entity : CUSTOMER
         $NAME$ = "" ;clear this variable in readiness for next customer

  4. To load the customer name into the field (NAME.HEADER), enter the following Proc code in the Frame Gets Focus trigger of the header frame: 
         
         ; trigger: Frame Gets Focus
         ; frame : HEADER
         if ($page = 1) ;on first page
            NAME.HEADER = "All Customers" ;general title
         else
           if ($NAME$ = "") ;first page for a particular customer
                            ;LPO of previous customer cleared $name$
              NAME.HEADER = "..." ;name appears below, in CUSTOMER entity
           else
              NAME.HEADER = $NAME$ ;print name of current customer
           endif
         endif

  5. Draw a break frame INV_TITLE, and in the frame, a field and column titles of the INVOICE entity. The text must appear in exactly the right position. 

  6. At the desired point in the print process, enter a printbreak statement to print the INV_TITLE break frame. 
         
         ; trigger: Occurrence Gets Focus
         ; entity : INVOICE
         compare/previous "INVOICE"  ;check that this is the first occurrence (no previous invoice)
         if ($result != 1)           :if so
             printbreak "INV_TITLE"  ;print the break frame INV_TITLE
         endif

**Related Information**  

Headers, Trailers, and Break Frames

Printing Headers, Footers, and Inline Headers