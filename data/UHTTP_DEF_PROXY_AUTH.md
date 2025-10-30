[📋 Table of Contents](../toc.md)

---

# $UHTTP_DEF_PROXY_AUTH

Assignment setting that determines the default authentication schema to be used by the proxy server (if used) when processing UHTTP SEND requests.

$UHTTP_DEF_PROXY_AUTH {=} B | L | N

## Values

  * B for Basic

  * L for NTLM

  * N for Negotiate, (chooses between NTLM and Kerberos)

## Defaults

Assignment file: |  Application assignment file  
---|---  
Section: |  [[PROXY_SETTINGS]](PROXY_SETTINGS_B7C51DA2329929B520427327E759A6DD.html "The \[PROXY_SETTINGS\] section is used to configure a proxy server for use by the UHTTP component.")  
Default value: |  B if user names are provided in the UHTTP SEND operation  
  
## Description

When this setting is defined, and the UHTTP SEND operation does not specify a user name and password for a proxy server, the credentials of the current Windows user will be used for authentication. This functionality is not available under Unix.

If this setting is omitted, and the SEND operation specifies a user name but no authentication scheme, Basic authentication is used.

The default authentication scheme can be overridden by specifying a scheme in the Username parameter of the UHTTP SEND operation. 

**Related Information**  

SEND

Authentication with UHTTP