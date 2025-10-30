[📋 Table of Contents](../toc.md)

---

# Handling Data Validation Errors 

When the validation process fails, Proc functions provide information about the failure.

When an error occurs:

  * [$status](status.md "Return or set the current condition code.") contains a negative value 

  * [$procerror](procerror.md "Return the reason for an error in Proc execution.") gives the detailed reason 

  * [$procerrorcontext](procerrorcontext.md "Return the location of the error specified by $procerror.") identifies exactly where the error occurred in Proc 

  * [$dataerrorcontext](dataerrorcontext.md "Return the context of the last validation error.") identifies the data context where the error occurred 

If declarative or procedural validation fails, Uniface activates the field-level or entity-level On Error trigger as appropriate for each occurrence, and sets $error to the relevant value to indicate why the validation process has failed. $error is set to: 

  * 0140 for the Validate Field trigger 

  * 0147 for the Validate Key or Validate Occurrence trigger 

After validation is completed, $status, $procerror, and $dataerrorcontext are set to reflect the first validation error encountered by the validate statement. These functions therefore provide different values during the validation process: 

  * During the validation process, $status, $procerror, $dataerrorcontext, and $procerrorcontext return values for the _current_ validation error. 

  * After validation is completed, $status, $procerror and $dataerrorcontext return values for the _first_ error encountered in the validation process. 

For example, when validation of an occurrence is requested, Uniface first attempts to validate the first field of the primary key. If validation fails for the first field of the primary key, Uniface activates the On Error trigger for that field.