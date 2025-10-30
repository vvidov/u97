[📋 Table of Contents](../toc.md)

---

# $nlscase

Return the current value of the NLS case setting, or set it to a new value to apply or ignore locale-based case conversion rules.

$nlscase ="nlslocale" | "classic"

Result = $nlscase

## Arguments

  * nlslocaleapply case conversion rules for the current locale (if not set to classic) when using case conversion Proc commands such as $uppercase and $lowercase

  * classicignore locale-based case conversion rules when using case conversion Proc commands such as $uppercase and $lowercase. Convert characters on a character-by-character basis according to the Unicode definitions. 

## Return Values

Returns the current setting.

## Use

Allowed in all Uniface component types.

## Description

When setting $nlscase, you can specify a string, field, or variable that evaluates to a string.

Setting $nlscase overrides the value set by $NLS_CASE, if specified. The value of $nlscase itself can be overridden by specifying a locale qualifier in $uppercase or $lowercase.

The following Proc instructions are available for converting between uppercase and lowercase:

  * lowercase
  * uppercase
  * $lowercase
  * $uppercase

For example, if $NLS_LOCALE is set to en_US, the following code will turn off locale-based conversion.

     $nlscase = "classic"
    FIELD1 = $uppercase (" Gro-Gerau")
    ;Result: FIELD1 =  GRO-GERAU

The character, which would have been converted to SS if locale-based rules were applied, is not converted.

Table 1. History Version |  Change  
---|---  
9.4.01 |  Introduced  

**Related Information**  

Case Conversion

$NLS_LOCALE