[📋 Table of Contents](../toc.md)

---

# Triggers for Special Purposes

There are also specialized triggers for data validation and printing.

Purpose |  Trigger |  Comments  
---|---|---  
Data validation  |  Validate Field Validate Key Validate Occurrence |  Activated by the structure editor when data validation checks must be carried out.  For more information, see [Data Validation](Data_validation1.md "Uniface validates modified data to ensure that it is correct, meaning that it conforms to the declarative and procedural rules defined by the developer. Declarative validation is based on model-level definitions for your fields and entities. Procedural validation is provided by the Validate triggers. Validation can be initiated explicitly or implicitly.").   
Changed value  |  Value Changed |  Valid only for some widget types. Activated when the user changes the value of a widget for which this trigger is supported.   
Printing |  [Leave Printed Occurrence](Leave_Printed_Occurrence.md "Location for handling the processing that should occur after an occurrence is printed.") |  Activated after the last line of an occurrence has been written to a print device or file. This is an ideal place for checking if there is enough space left on the page for the next occurrence, for example, or for adding values to running totals.