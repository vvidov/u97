[📋 Table of Contents](../toc.md)

---

# packing code

A mapping between a Uniface data type and a DBMS data type.

When writing a field, Uniface passes the data and a valid packing code to the DBMS driver. The driver uses the packing code to determine the appropriate data type for storing the information in the target DBMS.