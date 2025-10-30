[📋 Table of Contents](../toc.md)

---

# Data Validation

Uniface validates modified data to ensure that it is correct, meaning that it conforms to the declarative and procedural rules defined by the developer. Declarative validation is based on model-level definitions for your fields and entities. Procedural validation is provided by the Validate triggers. Validation can be initiated explicitly or implicitly.

Data can be modified by the user in an interactive session, or by ProcScript instructions in any component type. In either case, modified data is validated the moment there is a need for it, for example, on a store to the database. You can also force data validation using the Proc functions validate, validateocc, validatekey, and validatefield. 

In Form components, validation is automatically initiated when the user navigates out of a modified object. By default, a field is prevented from losing focus when validation fails, but this can be changed by redefining the error triggers. You can check whether a field, key, or occurrence requires validation using the ProcScript functions $fieldvalidation, $keyvalidation, or $occvalidation.

**Subtopics**

  * Declarative Validation  
In declarative validation, Uniface checks the data against constraints in object definitions, such as the data type and field syntax. Uniface always checks declarative constraints before procedural constraints.
  * Procedural Validation  
In procedural validation, the data is checked to ensure it conforms to constraints that are defined in the Validation triggers. 
  * Validation Process Flow  
For Uniface forms that are run interactively, events that change focus are the events that start implicit validation. Uniface does not activate the Leave triggers in components that have no user interaction, such as hidden forms and Uniface services and server pages. 
  * Levels at Which Validation Can Occur  
The validation process occurs at various object levels. Both declarative and procedural validation are considered to be part of the validation process, not just the activation of the validate triggers.
  * [Application Architectures and Validation](Application_architectures_and_validation.md)  
The validation strategy selected often depends on the application architecture. 

**Proc for Validation**  

store

validate

validatefield

validatekey

validateocc

[$fieldvalidation](fieldvalidation.md "Identify whether a field requires validation.")

[$keyvalidation](keyvalidation.md "Identify whether a key requires validation.")

[$occvalidation](occvalidation.md "Identify whether an occurrence requires validation.")

**Related Information**  

Validation in Web Applications