[📋 Table of Contents](../toc.md)

---

# [PROXY_SETTINGS]

The [PROXY_SETTINGS] section is used to configure a proxy server for use by the UHTTP component.

Setting {=} Value

## Arguments

  * Setting is the name of the proxy setting.

  * Value is the value of the setting.

The following example assignment file specifies a number of proxy settings:

     [PROXY_SETTINGS]
    $SERVER = 
    $UHTTP_DEF_PROXY_AUTH = BL
    $BYPASS = 
    $DO_NOT_USE_REGISTRY = 1

![Note icon](../images/note_icon.gif)Note: $DO_NOT_USE_REGISTRY is relevant only for Microsoft Windows platforms.

**Proxy Settings**  

[$BYPASS](BYPASS.md "Set the host identifiers or IP addresses to which the UHTTP component should connect directly,and not through a proxy server.")

[$DO_NOT_USE_REGISTRY](DO_NOT_USE_REGISTRY.md "Specify whether the UHTTP component uses registry settings on Microsoft Windows systems.")

[$SERVER](SERVER.md "Set the proxy server to be used by the UHTTP component.")

[$UHTTP_DEF_PROXY_AUTH](UHTTP_DEF_PROXY_AUTH.md "Assignment setting that determines the default authentication schema to be used by the proxy server \(if used\) when processing UHTTP SEND requests.")