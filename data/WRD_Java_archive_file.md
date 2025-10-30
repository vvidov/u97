[📋 Table of Contents](../toc.md)

---

# wrd.jar

The wrd.jar file is a Java archive containing the Uniface servlets.

## Description

The Uniface servlets are a set of Java servlets capable of handling HTTP requests received by the Web server that need to be sent to Uniface.

The archive file contains the following servlets:

  * WRDWeb Request Dispatcher for Uniface web applications (static and dynamic server pages)

  * SRDSOAP Request Dispatcher for web services

## Checking the Version Number

The wrd.jar file is updated with each Uniface release, and sometimes in patches and service packs. To check the version that you are using, you can do one of the following:

  * In a web browser, enter the URL for the WRD_Version, for example: 

http:localhost:8080/uniface/wrd/WRD_Version

If necessary, replace localhost with the host ID and 8080 with the port number of the web server in which the WRD servlet is running.

  * Extract and open the manifest.mf file in the wrd.jar. By default, wrd.jar is located in the \common\tomcat\lib directory of your Uniface installation.

**Related Information**  

[SOAP Request Dispatcher (SRD)](UNIFACE_SOAP_Request_Dispatcher.md "The Uniface SOAP Request Dispatcher \(SRD\) is a Java servlet that is responsible for brokering SOAP requests and WSDL requests.")

[Web Request Dispatcher (WRD)](UNIFACE_Web_Request_Dispatcher.md "The Uniface Web Request Dispatcher \(WRD\) is a Java servlet that is responsible for brokering requests and maintaining connections between web servers and the Uniface Router. The WRD communicates with the Uniface Server via the Uniface Router.")