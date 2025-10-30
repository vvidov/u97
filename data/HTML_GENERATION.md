[📋 Table of Contents](../toc.md)

---

# $HTML_GENERATION

Set the number of comment lines Uniface inserts in a web page generated from a server page. 

$HTML_GENERATION {=} {MINIMAL | STANDARD | VERBOSE}

## Values

  * MINIMALfilters all comment lines; default. 

  * STANDARDfilters Uniface-generated comments lines. 

  * VERBOSEinstructs Uniface to include all comment lines in a Web page. 

## Defaults

Assignment file: |  server assignment files   
---|---  
Section: |  [WEB]  
Default value: |  MINIMAL  
  
## Description

$HTML_GENERATION filters HTML comments, allowing differing numbers of comments during deployment and development phases, without recoding. 

![Note icon](../images/note_icon.gif)Note:  Comment lines inside <SCRIPT></SCRIPT> blocks are never removed by $HTML_GENERATION. 

The default is MINIMAL, which is applied when $HTML_GENERATION is omitted, a value is omitted, or an incorrect value is provided. 

Version |  Change  
---|---  
9.7.01 |  Location changed to [WEB] from [SETTINGS].  
The [SETTINGS]. location is deprecated (although still accepted).