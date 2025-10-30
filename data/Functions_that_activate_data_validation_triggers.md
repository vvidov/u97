[📋 Table of Contents](../toc.md)

---

# Activation of Data Validation Triggers 

Data validation triggers are activated in response to user actions and allow the developer to control what a user does to the data in fields in the form. 

Data validation triggers are activated when the active path changes, for example, when the user moves from one field to the next. They are activated after declarative definitions are verified, before the corresponding event completion trigger is activated, and before triggers for the new active path are activated. 

  * For each field node in the old active path, the ValidateField trigger and the LeaveField trigger are activated. 

  * If the field is part of the primary key, the ValidateKey trigger and the LeaveModifiedKey trigger are activated. 

  * For each entity node in the old active path, the ValidateOccurrence trigger and the LeaveModifiedOccurrence trigger is activated, if necessary. 

  * If a trigger is not defined, it is not activated. However, by default, the ValidateKey trigger contains Proc code to prevent error situations from occurring, so it is always activated if required. 

Table 1. Data Validation Triggers and Corresponding Event Completion Triggers Data validation trigger  |  Event completion trigger   
---|---  
Validate Field  |  Leave Field   
Validate Key  |  Leave Modified Key   
Validate Occurrence  |  Leave Modified Occurrence   
  
The data validation triggers are also activated in services, either implicitly with store or explicitly with validatefield, validatekey, validateocc, or validate. The event completion triggers are not activated in this case. 

**Related Information**  

[Data Validation](Data_validation1.md "Uniface validates modified data to ensure that it is correct, meaning that it conforms to the declarative and procedural rules defined by the developer. Declarative validation is based on model-level definitions for your fields and entities. Procedural validation is provided by the Validate triggers. Validation can be initiated explicitly or implicitly.")

store

validate

validatefield

validatekey

validateocc