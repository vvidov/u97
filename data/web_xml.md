[📋 Table of Contents](../toc.md)

---

# web.xml

Configuration file of the web application. 

Type| Value  
---|---  
Default location: |  UnifaceInstallDir\uniface\webapps\uniface\WEB-INF.  On iSeries, it is not installed; it is found on the CD in the uniface/webapps/uniface/WEB-INF directory.  
  
## Description

The web.xml file contains the web application deployment descriptors used by Java-based web servers. The Uniface servlets run in the environment of the web application; settings for the Uniface servlets, WRD and SRD, are stored in the web.xml file.

## Settings

The settings for the servlets are grouped in servlet configuration sections, one for each servlet. The web.xml file uses the following format to configure servlet settings:

     <web-app>
    
    <servlet>
    <servlet-name>ServletName</servlet-name>
    <servlet-class>ServletClass</servlet-class>
    <init-param>
    <param-name>ParamName<param-name>
    <param-value>ParamValue<param-value>
    </init-param>
    ...
    </servlet>
    </web-app>

where 

  * ServletNamename of the servlet (for example, the Uniface servlet wrd) 

  * ServletClassJava class inplementing the servlet 

  * ParamNamename of the servlet configuration setting

  * ParamValuevalue of the setting

Table 1. Servlet Settings Setting  |  Description  
---|---  
[ASVTIMEOUT](ASVTIMEOUT.md "Specifies the period of time, in seconds, that the servlet waits for a reply or acknowledgment from the Uniface Server.") | Specifies the period of time, in seconds, that the servlet waits for a reply or acknowledgement from the Uniface Server.  
[AUTHORIZATION](AUTHORIZATION.md "Instructs the WRD that user authorization is required.") |  Instructs the servlet that user authorization is required.   
[DEFAULTENCODING](DEFAULTENCODING.md "Specifies the default encoding used for converting inbound and outbound HTML.") |  Specifies the default encoding used for converting inbound and outbound HTML.   
[ERRORDIR](ERRORDIR.md "Specifies the path to the parent directory for one or more directories \(one for each language\) that contain web error message pages. The WRD servlet requires read access to these directories.") | Specifies the path to the parent directory of the Web error message pages.  
[MAXFILEUPLOADSIZE](MAXFILEUPLOADSIZE.md "Specifies the maximum size, in kilobytes, of files that can be uploaded from the client to the server. This can be used to protect the Web server and the WRD against large uploads which would slow down the overall performance of a business-critical application.") |  Specifies the maximum size, in kilobytes, of files that can be uploaded from the client to the server.   
[MAXFILEUPLOADS](MAXFILEUPLOADS.md "Specifies the maximum number of files that can be uploaded during any one client session. If the number of uploads exceeds this number, the excess is ignored by the WRD.") |  Specifies the maximum number of files that can be uploaded during any one client session.  
[MIDDLEWARE](MIDDLEWARE.md "Specifies the middleware module to use and the path to a Uniface Server host.") |  Specifies the middleware module to use and the path to a Uniface Server host.   
[RESOURCEDIR](RESOURCEDIR.md "Specifies the directory that temporarily holds the downloadable resources.") |  Specifies the directory that temporarily holds the downloadable resources.  
[RESOURCETIMEOUT](RESOURCETIMEOUT.md "Specifies the maximum time, in minutes, that downloadable resources are cached by the WRD before they are deleted from the server.") |  Specifies the maximum time, in seconds, that downloadable resources are cached by the servlet before they are deleted from the server.   
[SESSIONCOOKIE](SESSIONCOOKIE.md "Specifies whether cookies can be accepted by the client browser.") |  Specifies whether cookies can be set on the client. Default value is TRUE. If set to dynamic, the servlet determines if the browser can accept cookies.   
[TESTABLE](TESTABLE.md "Specifies whether the test page \(Uniface Test Middleware Response \) can be displayed.") |  Boolean value to specify whether a test USP is displayed with the information page. Default value is TRUE.   
[UseRunPrefix](USERUNPREFIX.md "Specifies whether the WRD should handle references to documents on relative paths \(such as ../css/applic.css\).") | Specifies whether the WRD should handle references to documents on relative paths.   
[WEBAPPURL](WEBAPPURL.md "Specifies the absolute URL path of the Web application directory for the WRD Java servlet.") |  Specifies the absolute URL path of the Web application directory for the servlet.  
  
## File Sections

  * [SRD Servlet Section](SRD_servlet_settings.md "Section of the web.xml file containing the definition and settings for the SOAP Request Dispatcher \(SRD\).")

  * WRD Servlet Section

**Related Information**  

[Web Request Dispatcher (WRD)](UNIFACE_Web_Request_Dispatcher.md "The Uniface Web Request Dispatcher \(WRD\) is a Java servlet that is responsible for brokering requests and maintaining connections between web servers and the Uniface Router. The WRD communicates with the Uniface Server via the Uniface Router.")

[SOAP Request Dispatcher (SRD)](UNIFACE_SOAP_Request_Dispatcher.md "The Uniface SOAP Request Dispatcher \(SRD\) is a Java servlet that is responsible for brokering SOAP requests and WSDL requests.")