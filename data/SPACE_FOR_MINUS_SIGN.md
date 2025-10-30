[📋 Table of Contents](../toc.md)

---

# $SPACE_FOR_MINUS_SIGN

Add a trailing space for suppressed trailing minus (-) signs for positive numbers.

$SPACE_FOR_MINUS_SIGN {=} TRUE | FALSE

## Defaults

Assignment file: | client assignment files  
---|---  
Section: | [SETTINGS]  
Default value: | Uniface 8: FALSE, Uniface 9: TRUE  
  
## Description

Setting $SPACE_FOR_MINUS_SIGN = TRUE causes Uniface to add a trailing space for a positive number when the format contains a trailing minus sign, for example, DIS(b99-).

Since Uniface 61e, layout display code B (for "Spaces for suppressed zeros, minus (-) and plus (+) signs") has not worked in a consistent way. This setting has been introduced to enforce consistent behavior, yet allow for the current behavior in later versions of Uniface.