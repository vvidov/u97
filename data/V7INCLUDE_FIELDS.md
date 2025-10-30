[📋 Table of Contents](../toc.md)

---

# $V7_INCLUDE_FIELDS

Manage included fields (field lists) as in Uniface V7.

$V7_INCLUDE_FIELDS {= TRUE|FALSE}

## Defaults

Assignment file: | idf.asn  
---|---  
Section: | [SETTINGS]  
Default value: | None  
  
## Description

If the Field List  property of a component entity is set to Automatic, the $V7_INCLUDE_FIELDS assignment file setting causes Uniface to manage the fields as in V7, which is, at run time, to automatically include in the field list the following:

  * Foreign key fields

  * Fields for which the consecutive rule applies

Given two included fields, X and Y (automatically included because they are referenced in Proc code or painted on the component), if there are fewer than 5 other fields between X and Y that would _not_ normally be included, they are included as well. Otherwise they are excluded, which is the default behavior in Uniface V8. 

You must explicitly include the $V7_INCLUDE_FIELDS setting in your assignment file for it to take effect. If you omit it or set it to FALSE, the default V8 functionality applies.

The $V7_INCLUDE_FIELDS setting is meaningful only in the Uniface Development Environmentt. It has no effect in the Uniface runtime environment.

**Related Information**  

Field List