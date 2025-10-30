[📋 Table of Contents](../toc.md)

---

# Levels at Which Validation Can Occur

The validation process occurs at various object levels. Both declarative and procedural validation are considered to be part of the validation process, not just the activation of the validate triggers.

Validation at field, key, occurrence, or entity level can occur as part of the validation of a higher level or it can be initiated explicitly for that level. For example, the validation of a field can occur as part of the validation of an occurrence or by the validatefield statement. 

**Subtopics**

  * [Field-Level Validation](Field_level_validation.md)  
Validation of a field can be initiated the validatefield Proc statement, by an event that chages focus, or by cascading validation from a higher level of the component or application.
  * Key Validation  
Uniface recognizes primary keys, candidate keys, and index keys. Uniface always validates primary keys, but validation of candidate and index keys depends on the declarative and procedural constraints.
  * Occurence-Level Validation  
An occurrence may contain both fields and inner entities. It is possible to select between validating an occurrence with, or without, its inner entities. 
  * [Entity-Level Validation](Entity_level_validation.md)  
Validation of an entity can be initiated By the validate/e Proc statement or as part of the component validation.