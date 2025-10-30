[📋 Table of Contents](../toc.md)

---

# $MACRO_FIRST

Cause macros to be processed before the rest of the keyboard input queue is handled.

$MACRO_FIRST = TRUE | FALSE

## Defaults

Assignment file: | application assignment files  
---|---  
Section: | [SETTINGS]  
Default value: | FALSE  
  
## Description

The default behavior of Uniface is to process all other keys in the keyboard input queue until the queue is empty, and then to process any macros. Setting $MACRO_FIRST to TRUE causes macros to be processed before the rest of the keyboard input queue is handled.

**Related Information**  

Macro Definitions