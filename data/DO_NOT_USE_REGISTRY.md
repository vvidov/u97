[📋 Table of Contents](../toc.md)

---

# $DO_NOT_USE_REGISTRY

Specify whether the UHTTP component uses registry settings on Microsoft Windows systems. 

$DO_NOT_USE_REGISTRY {=} 0 | 1 

## Defaults

Assignment file: |  application files  
---|---  
Section: |  [[PROXY_SETTINGS]](PROXY_SETTINGS_B7C51DA2329929B520427327E759A6DD.html "The \[PROXY_SETTINGS\] section is used to configure a proxy server for use by the UHTTP component.")  
Values |  0use Registry settings if  $SERVER and $BYPASS are omitted 1do not use Registry settings  
Default value: |  none  
  
## Description

By default, on Microsoft Windows, the UHTTP component uses the registry settings to determine the proxy server and the servers that can be accessed directly, bypassing the proxy server. You can override the registry settings using the  $SERVER and $BYPASS assignment settings. 

You can use $DO_NOT_USE_REGISTRY to determine whether the UHTTP component uses registry settings on Microsoft Windows systems if  $SERVER and $BYPASS are omitted.

## Example: $DO_NOT_USE_REGISTRY

     [PROXY_SETTINGS]
    $DO_NOT_USE_REGISTRY = 1

**Related Information**  

UHTTP

[$BYPASS](BYPASS.md "Set the host identifiers or IP addresses to which the UHTTP component should connect directly,and not through a proxy server.")

$SERVER