[📋 Table of Contents](../toc.md)

---

# $JS_BASE_URL

Specify the URL where JavaScript files for dynamic server pages are located at runtime.

$JS_BASE_URL { = } URL

## Values

URLrelative path from the web server root to the location of the DSP JavaScript files at runtime

## Defaults

Assignment file: |  wasv.asn  
---|---  
Section: |  [WEB]  
Default value: |  ../common/dspjs  
  
## Description

By default, Uniface expects to find a component's .js file, whether copied during deployment or generated on-the-fly, in the ../common/dspjs directory relative to the page's base URL. For example, in the default installation, this would be  

You use the $JS_BASE_URL setting to specify a different URL (relative or absolute) in your Uniface Server's assignment file (wasv.asn in the standard installation).

Version |  Change  
---|---  
9.7.01 |  Location changed to [WEB] from [SETTINGS].  
The [SETTINGS]. location is deprecated (although still accepted).  
  
**Related Information**  

javascript

Client-Side Triggers and Operations