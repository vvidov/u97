[📋 Table of Contents](../toc.md)

---

# $PROMPT_SCROLL

Enable or disable automatic scrolling for the $prompt Proc function.

$PROMPT_SCROLL { = } TRUE | FALSE

## Defaults

Assignment file: | client assignment files  
---|---  
Section: | [SETTINGS]  
Default value: | TRUE  
  
## Description

If set to TRUE or if not defined, Uniface automatically scrolls to the field that is given focus by the $prompt Proc function.

Prior to Uniface 9.3, the default behavior was not to scroll automatically. To retain this behavior you must explicity set $PROMPT_SCROLL to FALSE.

**Related Information**  

[$prompt](prompt.md "Return or set the position for the cursor when the current Proc module ends.")