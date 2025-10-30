[📋 Table of Contents](../toc.md)

---

# Key Validation

Uniface recognizes primary keys, candidate keys, and index keys. Uniface always validates primary keys, but validation of candidate and index keys depends on the declarative and procedural constraints.

## Candidate Keys

When defining a candidate key, you can use the Validate property to determine how Uniface validates the candidate key at run time. If Validate is cleared, Uniface ignores the candidate key during the Validate Key process. If Validate is selected, Uniface applies the same validation checks to the candidate key as are applied to primary keys, and activates the Leave Modified Key trigger as appropriate in interactive sessions. By default, Uniface selects Validate for newly defined candidate keys. 

## Indexes

Indexes in Uniface are used to improve performance when searching for data in a database. They do not have to be unique. Uniface does not apply specific validation checks to indexes, although the following key-related validation functions also apply to indexes: 

  * [$keytype](keytype.md "Return the type of the specified key.")

  * [$keyfields](keyfields.md "Return a list of the fields that make up a key or index.")

## Validating a Key

The validation of a key can be initiated in the following ways: 

  * By an event that changes focus, such as going from a key field to a non-key field with the ^NEXT_FIELD structure editor function, prior to the Leave Modified Key trigger. 

  * As part of the validation of a higher level. 

The condition for key validation is either one of the following: 

  * A key field has been modified, and the key has not yet been validated successfully 

  * Validation is demanded for a key by setting [$keycheck](keycheck.md "Return or set the requirement for checking a key.")

## Validation Process

The process for validating a key is as follows: 

  1. Uniface validates all fields that are part of the key. 

  2. If the key is a compound key, Uniface checks that the key is complete. 

  3. Uniface activates the Validate Key trigger.