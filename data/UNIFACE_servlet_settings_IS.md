[📋 Table of Contents](../toc.md)

---

# Configuration Settings: Uniface Servlet

Uniface servlets run in the environment of the web application. Settings for the Uniface servlets, the WRDand SRD, are stored in the web.xml file, which is the configuration file of the web application.

The settings for the Uniface servlets are grouped in servlet configuration sections, one for each Uniface servlet. The web.xml file uses the following format to configure servlet settings:

    <web-app>
    
    <servlet>
    <servlet-name>ServletName</servlet-name>
    <servlet-class>ServletClass</servlet-class>
    <init-param>
    <param-name>ServletSetting<param-name>
    <param-value>ServletSettingValue<param-value>
    </init-param>
    ...
    </servlet>
    </web-app>

where: 

  * ServletNamename of the servlet (for example the Uniface servlet wrd or srd) 

  * ServletClassJava class inplementing the servlet 

  * ServletSettingname of the servlet setting

  * ServletSettingValuevalue of the servlet setting

**Subtopics**

  * [SRD Servlet Section](SRD_servlet_settings.md)  
Section of the web.xml file containing the definition and settings for the SOAP Request Dispatcher (SRD).
  * WRD Servlet Section  
Section of the web.xml file containing the definition and settings for the Web Request Dispatcher (WRD) 
  * [ASVTIMEOUT](ASVTIMEOUT.md)  
Specifies the period of time, in seconds, that the servlet waits for a reply or acknowledgment from the Uniface Server. 
  * [AUTHORIZATION](AUTHORIZATION.md)  
Instructs the WRD that user authorization is required. 
  * [DEFAULTENCODING](DEFAULTENCODING.md)  
Specifies the default encoding used for converting inbound and outbound HTML.
  * [ERRORDIR](ERRORDIR.md)  
Specifies the path to the parent directory for one or more directories (one for each language) that contain web error message pages. The WRD servlet requires read access to these directories. 
  * [MAXFILEUPLOADS](MAXFILEUPLOADS.md)  
Specifies the maximum number of files that can be uploaded during any one client session. If the number of uploads exceeds this number, the excess is ignored by the WRD. 
  * [MAXFILEUPLOADSIZE](MAXFILEUPLOADSIZE.md)  
Specifies the maximum size, in kilobytes, of files that can be uploaded from the client to the server. This can be used to protect the Web server and the WRD against large uploads which would slow down the overall performance of a business-critical application. 
  * [MIDDLEWARE](MIDDLEWARE.md)  
Specifies the middleware module to use and the path to a Uniface Server host. 
  * [RESOURCEDIR](RESOURCEDIR.md)  
Specifies the directory that temporarily holds the downloadable resources. 
  * [RESOURCETIMEOUT](RESOURCETIMEOUT.md)  
Specifies the maximum time, in minutes, that downloadable resources are cached by the WRD before they are deleted from the server. 
  * [SESSIONCOOKIE](SESSIONCOOKIE.md)  
Specifies whether cookies can be accepted by the client browser. 
  * [TESTABLE](TESTABLE.md)  
Specifies whether the test page (Uniface Test Middleware Response ) can be displayed. 
  * UseRunPrefix  
Specifies whether the WRD should handle references to documents on relative paths (such as ../css/applic.css). 
  * WEBAPPURL  
Specifies the absolute URL path of the Web application directory for the WRD Java servlet. 

**Related Information**  

[Java Servlets](Java_servlets.md "The Java Servlet API is a standard extension to Java that enables web application developers to extend the functionality of a web server.")

Web Request Dispatcher (WRD)

SOAP Request Dispatcher (SRD)