[📋 Table of Contents](../toc.md)

---

# WEBAPPURL

Specifies the absolute URL path of the Web application directory for the WRD Java servlet. 

## Description

This setting is used to translate the relative paths used in the HTML skeleton files (for example ../css/applic.css) into absolute paths that the browser can use to access the required file. For example, when a client tries to access the css/applic.css file, the Web server sends a redirect message to the Web browser, which instructs it to obtain the object from WebApp/css/applic.css. 

The syntax for the WEBAPPURL parameter is: 

WebApp, where WebApp is the name of your Web application, for example /unifaceweb.

Default if omitted: It will be reconstructed from the request, when possible.

![Note icon](../images/note_icon.gif)Note: This parameter has no effect in a self-contained Web application.

**Related Information**  

[UseRunPrefix](USERUNPREFIX.md "Specifies whether the WRD should handle references to documents on relative paths \(such as ../css/applic.css\).")