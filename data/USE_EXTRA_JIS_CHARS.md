[📋 Table of Contents](../toc.md)

---

# $USE_EXTRA_JIS_CHARS

Keep extra Japanese characters for compatibility.

$USE_EXTRA_JIS_CHARS { = } true | false

## Arguments

  * trueuse extra Japanese characters. This is the default value.

  * falsedon't use extra Japanese characters.

## Defaults

Assignment file:  |  Any application assignment file   
---|---  
Section:  |  [SETTINGS]   
Default value:  |  true  
  
## Description

For a Japanese environment, Uniface supports characters of JIS X 0208, NEC special characters, NEC selection of IBM extensions, and IBM extensions (only supported on Shift-JIS). In addition, Uniface supports some extra characters for compatibility reasons.

If you don't want to use those extra characters, set $USE_EXTRA_JIS_CHARS to false.