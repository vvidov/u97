[📋 Table of Contents](../toc.md)

---

# UseRunPrefix

Specifies whether the WRD should handle references to documents on relative paths (such as ../css/applic.css). 

Value |  Description  
---|---  
True|  The WRD Java servlet redirects a request, for example css/applic.css, to the root of the WRD servlet, or to the value of the WEBAPPURL setting.   
False| 

  * Relative paths starting with ../ will not be processed by the WRD, because the URL-pattern does not match. Therefore, the presence of relative paths, such as ../css/applic.css, will not cause errors.
  * The value of the WEBAPPURL setting is not used
  * If an existing URL contains the /run prefix, it is redirected a URL without the prefix.  For example,  is redirected to 

## Description

If UseRunPrefix is omitted, the default value is True. 

**Related Information**  

WEBAPPURL