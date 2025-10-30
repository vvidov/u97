[📋 Table of Contents](../toc.md)

---

# Overriding DBMS Connector Choice of Packing Code

It might be necessary to force a particular packing code because, for example, you are using 3GL routines which require or supply data (or both), in a format not considered optimal by the Uniface DBMS connector. To force a packing code, precede the packing code definition with the equals sign (=).

For example, if field DATE has data type Date and you want to force the use of packing code D2, enter =D2 as the packing code in the interface definition for DATE. The date is then stored as ASCII date yyymmdd, regardless of what the DBMS connector understands as the optimum storage format for date fields in that DBMS. Uniface still treats the field as a date field because of the data type definition. However, you should be aware of the impact of field-level vs. record-level DBMSs. 

Make sure the forced packing code is one supported by the database connector. If this is not the case, unexpected things can happen. See the relevant DBMS connector documentation for supported storage formats. 

**Related Information**  

[Database Connectors](DBMSConnectors.md "To access, retrieve, and store data, Uniface provides database connectors that translate Uniface I/O requests into the target database's data definition and manipulation languages.")

Storage Formats