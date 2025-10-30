[📋 Table of Contents](../toc.md)

---

# Field-Level Validation

Validation of a field can be initiated the validatefield Proc statement, by an event that chages focus, or by cascading validation from a higher level of the component or application.

For example, focus changes when the user goes to another field with the ^NEXT_FIELD structure editor function, prior to the Leave Field trigger. 

The conditions for field validation are either: 

  * Field data has been modified, and the field has not yet been validated successfully, or 

  * Validation is demanded for the field by setting $fieldcheck. 

## Validation Process

The process for validating a field is as follows: 

  1. Uniface carries out declarative checks for the field, based on the following settings in the Field Properties window of the Model Editor: 

     * Field syntax settings. 

     * Data type settings. 

     * ValRep lists. 

  2. Uniface activates the Validate Field trigger for the field, and executes procedural validation Proc written in the trigger. 

**Related Information**  

validatefield

[$fieldcheck](fieldcheck.md "Return or set the requirement for field checking.")

[Data Types](Data_types.md "Data types are classifications for data containers, such as fields, variables, parameters, and return values. They define the characteristics of the data and determine how the data is handled during processing and storage.")