[📋 Table of Contents](../toc.md)

---

# Defining the Layout of Reports

Use report components to print data from one or more entities.

  1. Choose Editors ► Reports and create a new report component. (See [Defining Development Objects](definingDevelopmentObjects.md "Use the editors available from the Editors menu to create and edit the various Uniface development objects.").)

  2. Define the component data structure, which determines the entities and fields to be printed, observing the following guidelines:

     * Draw multiple vertical occurrences only when appropriate. The print statement automatically handles the processing of all occurrences retrieved. 

     * To avoid wrapping in fixed length fields, make each field in the report the same size as its model definition. Data within one field wraps according to the horizontal size of the field frame in which it appears, so when the size of the field frame is equal to the fixed size of the field in the database, no wrapping occurs. 

     * For variable-length fields, it is advisable to make the field frame as wide as possible. 

     * If you do not want fields to be automatically expanded, use a non-database field and write Proc code to perform string extraction.

  3. To add information at the top and the bottom of the page, define a header frame and a trailer frame. To insert column headers, page breaks, or conditional information insert break frames. See [Defining Header, Trailer, and Break Frames](DefiningHeadersAndTrailersForPrinting.md "To add information at the top and the bottom of printed page, define a header frame and a trailer frame in a Report or Form used for printing. To conditionally include information in a report, define break frames.").

  4. To prevent widows and orphans in a printed frame or occurrence, select an entity or named area frame, right-click and choose a Printing option. 

**Related Information**  

Reports

[Define the Data Structure of Forms and Reports](defineComponentEntities.md "Component entities specify the data accessed by a component. For forms and reports, you define component entities and data structure using the layout editor.")

[Designing Components for Printing](componentsForPrinting.md "Any presentation component can be used for printing, but report components are the most appropriate choice when you need to provide specialized print control or batch processing. A report component does not allow user interaction or database I/O.")

Layouts for Printing