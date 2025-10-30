[📋 Table of Contents](../toc.md)

---

# Headers, Trailers, and Break Frames

Report components (and form components intended for printing) can have headers and trailers that appear at the top and bottom of printed pages, and inline headers or page breaks. These are defined using header frames, trailer frames, and break frames.

Header, trailer, and break frames can contain labels and fields, so they can be used to print titles, column headings, date and time, page numbers, subtotals and totals, or even to suppress printing. 

Each frame has a Frame Gets Focus trigger which can be used to provide values for the fields displayed in the frame, such as the data and time or current page number.

## Header and Trailer Frames

If defined, header and trailer frames are automatically printed on each page. They have no connection with the database and have no relationship with any of the entities drawn on the report. These frames can only contain information which is not directly retrievable from the database, so they cannot contain entity frames. 

A component can only have one header and one trailer frame, and each frame is printed exactly as it has been drawn. Unlike component fields, fields in headers or trailers frames do not expand when printing. 

## Break Frames

Break frames are printed only when an event occurs. Unlike header and trailer frames, they can include information that is related to the data. Break frames can be used to conditionally include information in a report, such as messages that depend on the number of occurrences retrieved, totals and subtotals, or for displaying front or back pages. If an entity has no occurrences, you can suppress the entity and print a break frame instead. 

Break frames are defined at the bottom of the component but are only inserted in the report output by the printbreak Proc statement in the Occurrence Gets Focus trigger or the Leave Printed Occurrence trigger. 

**Subtopics**

  * [Defining Header, Trailer, and Break Frames](DefiningHeadersAndTrailersForPrinting.md)  
To add information at the top and the bottom of printed page, define a header frame and a trailer frame in a Report or Form used for printing. To conditionally include information in a report, define break frames.

**Related Information**  

[Defining Header, Trailer, and Break Frames](DefiningHeadersAndTrailersForPrinting.md "To add information at the top and the bottom of printed page, define a header frame and a trailer frame in a Report or Form used for printing. To conditionally include information in a report, define break frames.")

[Layouts for Printing](PrintingExamples.md)

[Frame Gets Focus](FrameGetsFocus.md "Location for handling the event of the frame getting focus \(this is usually when the frame is about to be printed\).")

[printbreak](printbreak.md "Print the specified break frame.")