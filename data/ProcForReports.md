[📋 Table of Contents](../toc.md)

---

# Proc for Printing and Reports

The Proc language provides print-specific statements and functions, but there are also instructions that should be avoided in reports.

The following Proc statements and functions are useful for printing: 

Table 1. Proc for Printing and Reports  Proc Instruction  |  Description   
---|---  
[eject](eject.md "Eject a page when printing.") | Ejects a page when printing. Useful in the Occurrence Gets Focus and Leave Printed Occurrence triggers   
skip | Skips a specified number of lines when printing. Useful in the Occurrence Gets Focus and Leave Printed Occurrence triggers   
[compare](compare.md "Compare fields of two adjacent occurrences.") | Compares fields of two adjacent occurrences. Useful for deciding when to print totals, subtotals, averages, optional text, and so on  
[print](print.md "Activate printing.") | Activate printing   
[$batch](batch.md "Return or set the batch mode indicator.") | Tests whether Uniface is running in batch mode, that is, that the application was started with the /bat switch.  
[$clock](clock.md "Return the system time or convert the argument to the Time data type.") | Returns the current system time. Use to print the time in header or trailer fields, or to log printing times in a log file. For example, to show the time a report was sent to printer: REPORTTIME.HEADER = $clock  
[$datim](datim.md "Return the system date and time or convert the argument to the Datetime data type.") | Returns the current system date and time. Use to print the date in header or trailer fields. For example: REPORTDATE.HEADER = $datim  
[$empty](empty.md "Check whether an entity or a named area frame is empty.") | Tests whether a specified entity, or entity within a named area frame, is empty. Useful in the Occurrence Gets Focus trigger to decide whether or not to print occurrences  
[$lines](lines.md "Return the number of lines remaining on the current page.") | Returns the number of empty lines left on the page, excluding header and trailer frames. Use $lines to test whether there is enough space left to print your break frame, or to start printing a new occurrence on the current page.  
[$next](next.md "Return the value of the next occurrence of a field.") | Returns the field value of the next occurrence   
[$page](page.md "Return the current page number.") | Returns the page number currently being printed. Use to assign the page number to fields in a header or trailer frame.   
[$previous](previous.md "Return the value of the field in the previous occurrence.") | Returns the field value of the previous occurrence   
[$printing](printing.md "Return a status indicating whether the current component is printing.") | Test whether Uniface is printing the current form. This can be useful in the Occurrence Gets Focus trigger, for example, if a form is used for both data entry and printing.   
[$totlines](totlines.md "Return the total number of lines available on the page for printing.") | Returns the total number of lines available on the page for printing, excluding any header or trailer frames.  
  
## Proc to be Used with Caution When Printing

The following Proc functions can also be used for printing, but because they only return the number lines required to print without exapnsion, it is usually easier to set the Print on Same Page property.

  * [$framedepth](framedepth.md "Return the number of lines needed to print a frame as drawn on the component, without allowing for expansion")returns the number of lines needed to print a frame, as drawn on the component without allowing for expansion. 

  * [$occdepth](occdepth.md "Return the depth of the painted occurrence.")returns the number of lines needed to print an occurrence as drawn on the component, without expansion.

##  Proc That is Inapplicable for Reports

Users do not interact with report components, so do not use the Proc statements that require user interaction in reports. For example:

  * askmess

  * apexit

  * display

  * edit

  * help

  * run