[📋 Table of Contents](../toc.md)

---

# Triggers Activated by Proc

All triggers that are not activated by structure editor functions are activated by Proc statements, with the exception of Asynch Interrupt triggers, which are activated by external events. 

Table 1. Proc Instructions that Activate Ttriggers Proc statement  |  Trigger activated  |  Notes   
---|---|---  
edit/nowander |  OccurrenceGetsFocus  | edit on its own does not activate Occurrence Gets Focus.   
edit field_name |  OccurrenceGetsFocus  |    
macro |  Menu |  When the macro statement is used in a form with behavior Menu and the macro has completed.   
read |  Decrypt |  For each field with Proc code in the Decrypt trigger.   
remocc |  Delete |  When a store is executed.   
 |  DeleteUp |  When a store is executed, if the occurrence is an up entity.   
retrieve |  Read |  For each painted occurrence (usually a read in each Read trigger), when an edit or display is used.   
run |  Execute |  Of the form that has been run.   
set $fieldcheck |  LeaveField |  As if the user had modified the field, when the field is left (unless via a setocc).   
set $occcheck |  LeaveModifiedOccurrence  |  As if the user had modified data in an occurrence and left it.   
setocc |  Read |  If the occurrence has not been fetched from the database. This trigger is always activated immediately.   
 |  LeaveModifiedKey  |  If the current field is a primary key and has been modified.   
 |  OccurrenceGetsFocus  |  For the current occurrence.   
setformfocus |  FormLosesFocus  |  Of the form losing focus.   
 |  FormGetsFocus  |  Of the form getting focus.   
store |  ValidateField  |  For each modified field.   
 |  ValidateKey  |  For each modified key.   
 |  ValidateOccurrence  |  For each modified occurrence.   
 |  Write  |  For each modified occurrence.   
 |  WriteUp  |  For each modified occurrence of the up entity.   
 |  Delete |  For each removed occurrence, or once for each inner entity in a cascading delete.   
 |  DeleteUp  |  For each removed occurrence of an up entity.   
validate |  ValidateField  |  For each modified field.   
 |  ValidateKey  |  For each modified key.   
 |  ValidateOccurrence  |  For each modified occurrence.   
validatefield |  ValidateField  |  For the field.   
validatekey |  ValidateField  |  For each modified field of the key.   
 |  ValidateKey  |  For the key.   
validateocc |  ValidateField  |  For each modified field of the occurrence.   
 |  ValidateKey  |  For each modified key of the occurrence.   
 |  ValidateOccurrence  |  For the occurrence.   
write |  Encrypt  |  For each field with Proc code in the Encrypt trigger.   
$prompt |  ValidateField  |  If the current field was modified.   
 |  LeaveField  |  Of the current field.   
 |  ValidateKey  LeaveModifiedKey  |  If the current field is a key field, if some key field has been modified, and if the specified field is in another entity or is a non-primary key field is in the same entity.   
 |  ValidateOccurrence  |  If the specified field is in another occurrence.   
 |  LeaveModifiedOccurrence  |    
 |  OccurrenceGetsFocus  |  If the specified field is in another entity, and this entity is not in the active path.