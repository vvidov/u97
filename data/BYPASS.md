[📋 Table of Contents](../toc.md)

---

# $BYPASS

Set the host identifiers or IP addresses to which the UHTTP component should connect directly,and not through a proxy server. 

$BYPASS {=} HostList

## Arguments

HostListcomma-separated list of host identifiers or IP addresses. 

## Defaults

Assignment file: |  application files  
---|---  
Section: |  [[PROXY_SETTINGS]](PROXY_SETTINGS_B7C51DA2329929B520427327E759A6DD.html "The \[PROXY_SETTINGS\] section is used to configure a proxy server for use by the UHTTP component.")  
Default value: |  none  
  
## Description

On Microsoft Windows systems, if $BYPASS is omitted, the UHTTP component uses the registry settings. 

## Example: $BYPASS

     [PROXY_SETTINGS]
    $BYPASS =  aweb.*

**Related Information**  

UHTTP