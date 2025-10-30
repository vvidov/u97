[📋 Table of Contents](../toc.md)

---

# $LANGUAGE

Assign the language for global objects. 

$LANGUAGE {=} LanguageSetupName

## Defaults

Assignment file: | Any application assignment file  
---|---  
Section: | [SETTINGS]  
Default value: | None  
  
## Description

$LANGUAGE defines the language that is to be used for the application session. This determines the language setup used. In addition, the language selected, along with the library selected, affects the global messages, help texts, menu bar, menus, and glyphs that are used. 

You can use the Proc function $language to test or to set the current language. 

## Example: $LANGUAGE

    ; set language to French
    $LANGUAGE = F

**Related Information**  

Language Setups

[$language](language.md "Return or set the current language code.")