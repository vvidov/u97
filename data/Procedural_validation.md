[📋 Table of Contents](../toc.md)

---

# Procedural Validation 

In procedural validation, the data is checked to ensure it conforms to constraints that are defined in the Validation triggers. 

For example, a procedural constraint can parse a citizen's identity number to obtain a date of birth. This date of birth can then be used to allow or disallow the data. 

Uniface handles procedural validation by executing the Proc code in the following triggers. 

  * Validate Field 

  * Validate Key 

  * Validate Occurrence 

These triggers are intended for implementing field-level and entity-level business rules. (It is recommended to define these triggers in the application model.) 

They are only available in Uniface forms, services, and server pages. They are not in available in report components because Uniface reports are read-only so no data is modified. 

**Subtopics**

  * Validation and Modification Flags  
All fields, keys, and occurrences have validation and modification flags which are used to determine data should be validated or stored. In general, when the content of a field is changed, the associated validation and modification flags are set to TRUE. 
  * Proc for Data Validation  
Proc instructions can be used to explicitly validate data, set validation conditions, check modification and validation status, and handle errors.
  * [Dynamic Validation](Dynamic_validation.md)  
Procedural validation is not necessarily fixed at compile time. By using the $condition and $expression functions, it is possible to change complex mathematical validation rules in a deployed application. These functions interpret mathematical expressions at run time. The expressions can be entered by a user or read from a database. 
  * [Handling Data Validation Errors](Handling_data_validation_errors.md)  
When the validation process fails, Proc functions provide information about the failure.