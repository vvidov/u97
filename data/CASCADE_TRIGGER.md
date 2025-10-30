[📋 Table of Contents](../toc.md)

---

# $CASCADE_TRIGGER

Activate the Delete trigger for all removed occurrences. 

$CASCADE_TRIGGER

## Defaults

Assignment file: | client assignment files  
---|---  
Section: | [SETTINGS]  
Default value: | None  
  
## Description

$CASCADE_TRIGGER ensures that the processing initiated by store or erase activates the Delete trigger for all inner down entities, including the innermost. 

When this setting is not present, the innermost entity is deleted with the connector function request * (Wildcard delete/nullify). In this case, the Delete trigger for the innermost entity is not activated.