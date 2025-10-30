[📋 Table of Contents](../toc.md)

---

# $VMS_FILENAME_TRANSLATION

Determines whether square brackets in file names are treated as directory delimitors.

$VMS_FILENAME_TRANSLATION { = } true | false

## Arguments

truesquare brackets ([ ]) are treated as directory separators, as they are on VAX systems

falsesquare brackets are treated as part of the file name

## Defaults

Assignment file: | usys.asn, application.asn  
---|---  
Section: | [SETTINGS]  
Default value: | On VMS: true Other platforms: false  
  
## Description

On OpenVMS, square brackets are used as directory indicators, whereas on Windows they can be part of the file name, often indicating a version. For example:

C:\TMP\ALS\20060[1].TXT

The $VMS_FILENAME_TRANSLATION setting ensures that file management Proc is correctly interpreted by Uniface, regardless of the platform on which it runs.

![Caution icon](../images/caution_icon.jpg)Caution:

If your application is deployed on both OpenVMS and Windows platforms, you should avoid using square brackets in file name specification to ensure that code remains platform-independent.

**Related Information**  

Proc for File System Management