[📋 Table of Contents](../toc.md)

---

# $PROC_PROFILING_SEPARATOR

Set the profiling format. 

$PROC_PROFILING_SEPARATOR=SeparatorCode

## Arguments

SeparatorCodeone of: 

  * Golda Uniface separator, that is, GOLD semicolon ( ; ); default 

  * Taba Tab character 

  * Commaa comma (,) 

  * Semicolona semicolon (;) 

## Defaults

Assignment file: | client assignment files  
---|---  
Section: | [SETTINGS]  
Default value: | Gold  
  
## Description

$PROC_PROFILING_SEPARATOR determines which separator is used to separate the items in the profiling information. You can define a separator for use outside of Uniface.

The default separator is Gold ( ; ). 

## Example: $PROC_PROFILING_SEPARATOR

In this example, you define a comma to separate the profiling information. 

    $PROC_PROFILING_SEPARATOR=comma