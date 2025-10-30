[📋 Table of Contents](../toc.md)

---

# $WEB_CODE_BASE

Specify the location of the web syntax applet files. 

![Note icon](../images/note_icon.gif)Note: Deprecated (although still accepted). Use $CODE_SBASE in the [WEB] section instead.

$WEB_CODE_BASE =Path

## Defaults

Assignment file: |  client assignment files  
---|---  
Section: |  [SETTINGS]  
Default value: |  ..\common, if setting not used  
  
## Description

This setting is an alias for $CODE_BASE in the [WEB] section of the assignment file. If both are defined, Uniface will use the last value defined. For more information, see [$CODE_BASE](CODE_BASE.md "Specify the location of the web syntax applet files.").

Version |  Change  
---|---  
9.4.01 |  Introduced.   
9.7.01 |  Deprecated. Replaced by [WEB]\$CODE_BASE.