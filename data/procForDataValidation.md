[📋 Table of Contents](../toc.md)

---

# Proc for Data Validation

Proc instructions can be used to explicitly validate data, set validation conditions, check modification and validation status, and handle errors.

## Proc Statements for Data Validation

You can start validation for various object levels by the following Proc statements. 

Table 1. Proc Statements for Data Validation  Proc Statement  |  Action  |  Scope  
---|---|---  
validate |  Validate all data marked as modified.  |  Component entities  
validate/e |  Validate modified occurrences of an entity, and its inner entities |  Entity   
validate/o |  Validate the current occurrence of an entity and its inner entities  |  Occurrence, including inner entities   
validateocc |  Validate an occurrence  |  Occurrence, excluding inner entities   
validatekey |  Validate a key of the current occurrence.  |  Key   
validatefield |  Validate a field of the current occurrence. |  Field   
  
## Validation Status Functions

Validation status functions enable you to check whether or not an object requires validation. They are set when data is modified and reset after the data has been validated; they cannot be set by Proc code. 

  * [$fieldvalidation](fieldvalidation.md "Identify whether a field requires validation.")

  * [$keyvalidation](keyvalidation.md "Identify whether a key requires validation.")

  * [$occvalidation](occvalidation.md "Identify whether an occurrence requires validation.")

  * [$instancevalidation](instancevalidation.md "Identify whether data in the component instance requires validation.")

For more information, see Validation and Modification Flags.

##  Modification Status Functions

Modification functions enable you to check the modification status of an object. Validating an object does not reset any of these modification functions. The modification status is reset only on the completion of a store process. 

  * [$fieldmod](fieldmod.md "Return the modification status of a field.")

  * [$fielddbmod](fielddbmod.md "Return the modification status of a database field.")

  * [$keymod](keymod.md "Return an indication if the specified key has been modified.")

  * [$occmod](occmod.md "Return the modification status of an occurrence.")

  * [$occdbmod](occdbmod.md "Return the modification status of a database occurrence.")

  * [$formmod](formmod.md "Return the modification status of data in the current form.")

  * [$formdbmod](formdbmod.md "Return the modification status of database fields in the current form.")

  * [$instancemod](instancemod.md "Return the modification status of data in the current component instance.")

  * [$instancedbmod](instancedbmod.md "Return the modification status of database fields in the current component instance.")

##  Validation Request Functions 

There are situations where data can be new (not stored in the database) but validation flags are not set on. This often occurs when initial values are declared for a field in its Initial Value property, or assigned in Proc using /init (for example, FLD1/init=Value). Initial values are not taken into consideration for validation because they are not regarded as real data. To validate an initial value, you must explicitly request data validation for the field. 

The following Proc functions can be set to TRUE to force the validation of an object, regardless of the modification or validation status. 

  * [$fieldcheck](fieldcheck.md "Return or set the requirement for field checking.")

  * [$keycheck](keycheck.md "Return or set the requirement for checking a key.")

  * [$occcheck](occcheck.md "Return or set the requirement for checking an occurrence.")

Setting these functions ensures that the Validate triggers fire at the next opportunity (for example, when a store statement is issued). Alternatively, you can use the Proc validate statements to activate the Validate triggers immediately. 

Note that $occheck implicitly requests checking the fields and keys of an occurrence, in addition to flagging the Validate Occurrence trigger. Similarly, when a key is validated, the fields comprising the key are also validated. 

## Key Handling Functions

The following Proc functions obtain information about keys, including primary keys, candidate keys and index fields. 

  * [$curkey](curkey.md "Return the number of the current key in a Validate Key or Leave Modified Key trigger.")

  * [$totkeys](totkeys.md "Return the total number of keys for an entity.")

  * [$keyfields](keyfields.md "Return a list of the fields that make up a key or index.")

  * [$keytype](keytype.md "Return the type of the specified key.")

**Related Information**  

Validation and Modification Flags