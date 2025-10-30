[📋 Table of Contents](../toc.md)

---

# UHTTP_WPOST_FORM

Uniface logical that, on Windows platforms only, determines whether a default Content-Type header is added to POST requests. 

UHTTP_WPOST_FORM { = } T | F

## Arguments

  * Ta default Content-Type header is added on Windows platforms:

  * F (or any other value, or undefined)no Content-Type header is added on Windows platforms. Default.

The default behavior ensures backward compatibility with Uniface versions prior to 9.7.01.

## Defaults

Assignment file: |  Application assignment file  
---|---  
Section: |  [[LOGICALS]](_LOGICALS__15A4D2B42206DC1B1A5EFA06E98F7D72.html "Definitions in the \[LOGICALS\] section contain two-part assignments that you can use to establish logical values that can be accessed using the $logical Proc function.")  
Default value: |  F  
  
## Description

UHTTP_WPOST_FORM is a compatibility switch that enables you to make the behavior of the SEND operation consistent on both Windows and Unix. 

For historical reasons, there is a difference in behavior on Windows and Unix when using the POST method with the UHTTP SEND operation:

  * On Unix platforms, if no Content-Type header is specified in the Headers parameter when the POST method is used, the header Content-Type: application/x-www-form-urlencode is automatically added. 

  * On Windows, no Content-Type header is added.

To ensure that the default behavior is the same on all platforms, it is recommended that you set the logical UHTTP_WPOST_FORM = T in your assignment file. This ensures that the default Content-Type header is added for POST requests on both Uniface and Windows platforms. 

**Related Information**  

[SEND](SEND.md "Send an HTTP request.")