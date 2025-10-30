[📋 Table of Contents](../toc.md)

---

# JAVASCRIPT

Logical defining the location of JavaScript files for dynamic server pages during development.

JAVASCRIPT=FilePath

## Arguments

FilePathlocation of JavaScript files for DSPs during development. 

Default value:  |  uniface\webapps\uniface\dspjs  
---|---  
File section:  |  [[paths]](_PATHS__785342FA532BCBD24FFA020DB6AED279.html "The \[paths\] section specifies the locations of various software components.")  
  
## Description

In a default installation, the logical is set to the uniface\webapps\uniface\dspjs directory of the Uniface installation. This ensures that when you compile a DSP that has webtriggers or weboperations, the JavaScript files are generated in the correct location for the web server to find them during testing. 

![Note icon](../images/note_icon.gif)Note: If you change the default compilation location using the JAVASCRIPT setting, you also need to change the default runtime location using the $JS_BASE_URL assignment setting. Otherwise, the Uniface Server cannot find the generated JavaScript files.

## Example: Changing the Compilation and Runtime Locations of JavaScript Files

The following settings have been changed to point to a different location for compiled DSP .js files: UnifaceInstall\uniface\webapps\uniface\project1\.

INI file:

     [paths]
    javascript = uniface\webapps\uniface\project1  ; used by compiler

Assignment file:

     [WEB]
    $JS_BASE_URL = ../project1   ; used at runtime

**Related Information**  

[$JS_BASE_URL](JS_BASE_URL.md "Specify the URL where JavaScript files for dynamic server pages are located at runtime.")

[Client-Side Triggers and Operations](ClientSideTriggersAndOperations.md "Client-side triggers and operations are run in the browser on the client and are implemented in JavaScript. They can be used only in dynamic server pages.")

webtrigger

weboperation