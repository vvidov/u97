[📋 Table of Contents](../toc.md)

---

# unicode

Enable or disable the W packing code.

USYS$DBE_PARAMS unicode = on | off

## Description

If this option is not specified, the W packing code is enabled (unicode = on). This means that:

  * Any Unicode UTF-8 character can be stored in the database, regardless of the code page specified by the $DEF_CHARSET assignment setting. 

  * The field length of the W field is longer to accomodate the extra bytes required, thus a W10 bcomes Char(40) in the database. 

If unicode = off, the W packing code is handled exactly the same as the C packing code. If $DEF_CHARSET is set to UTF-8, the W and C packingcode are equivalent (except for the field length; W10 is 40, whereas C10 is 10). If $DEF_CHARSET is set to another value, characters that don't exist in the $DEF_CHARSET character set are replaced by a substitution character.

**Related Information**  

Wide Character Packing Code (W)

$DEF_CHARSET