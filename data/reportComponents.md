[📋 Table of Contents](../toc.md)

---

# Reports

Report components are used to print data. They have no user interface and cannot be used to update the database. Because they are intended for print output, reports make use of headers, trailers, and break frames to format data and control printing.

A report definition defines the entities, layout, and pre- and post-processing logic needed to print a report. Unlike forms, a report component does not specify the number of occurrences. Uniface automatically prints all the retrieved occurrences and expands all data within the an occurrence or field. Data within one field wraps according to the horizontal size of the field as defined in the report. 

The execution and scope of operations are local to the report. Reports that are defined as self-contained cannot access global objects or general variables. When compiled, a report is saved as a file with the extension .rpt.

**Related Information**  

[Constructing Forms and Reports](definingFormsAndReports.md "Forms and resports are presentation components used in client/server applications.")

[Defining the Layout of Reports](DefiningReports.md "Use report components to print data from one or more entities.")

[Printing from Uniface](printing_1.md "Uniface supports printing from presentation components, which determine the content and layout of the data to be printed.")