[📋 Table of Contents](../toc.md)

---

#  UHTTP_DEF_AUTH

Uniface logical that determines the default authentication schema to be used by the web server when processing UHTTP SEND requests.

UHTTP_DEF_AUTH {=} B | L | N

## Values

  * B for Basic

  * L for NTLM

  * N for Negotiate, (chooses between NTLM and Kerberos)

## Defaults

Assignment file: |  Application assignment file  
---|---  
Section: |  [[LOGICALS]](_LOGICALS__15A4D2B42206DC1B1A5EFA06E98F7D72.html "Definitions in the \[LOGICALS\] section contain two-part assignments that you can use to establish logical values that can be accessed using the $logical Proc function.")  
Default value: |  B if user names are provided in the UHTTP SEND operation  
  
## Description

When this logical is set, and the UHTTP SEND operation does not specify a user name and password for the web server (URL), the credentials of the current Windows user will be used for authentication. This functionality is not available under Unix.

If this logical is omitted, and the SEND operation specifies a user name but no authentication scheme, Basic authentication is used.

The default authentication scheme can be overridden by specifying a scheme in the Username parameter of the UHTTP SEND operation. 

**Related Information**  

[SEND](SEND.md "Send an HTTP request.")

[Authentication with UHTTP](UHTTP_Authentication.md "The UHTTP component is used to send requests to a web server, often via a proxy server. One or both servers may require user credentials to authenticate the request.")