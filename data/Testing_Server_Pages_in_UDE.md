[📋 Table of Contents](../toc.md)

---

# Configuring the Web Test Environment

Uniface provides a default web environment that allows you to test your web applications in the Uniface Development Environment. This is automatically configured for the installation, but if you have configured the Development Environment differently, you can configure it to match your environment and preferences.

## Before You Begin

The default web testing environment is configured during installation and automatically started. It consists of the following:

Table 1. Default Web Testing and Deployment Environment Item |  Description  
---|---  
Apache Tomcat Web Server and Servlet Engine |  Web server including a servlet engine. For more information, see [Apache Tomcat](ApacheTomcat.md "Apache Tomcat is an open-source HTTP web server and servlet engine. It is delivered with Uniface as part of both its development and deployment installation suites.").  
Web Request Dispatcher(WRD) |  WRD is a servlet that runs in Apache Tomcat. For more information, see Web Request Dispatcher (WRD).  
Uniface Router |  Server that handles all communication between Uniface client applications and the Uniface Servers that execute the client requests. For more information, see Uniface Router.  
Uniface Server |  Server that enables Uniface clients to access remote resources or to execute remote components. The Uniface Router is responsible for all communication between the client and server. For more information, see Uniface Server.  
web.xml |  Configuration file for a Web application. It contains the configuration settings for the Uniface servlets (WRD and SRD). For more information, see web.xml.  
urouter.asn |  Uniface Router assignment file. Among other things, it defines the path to the Uniface Server. For more information, see urouter.asn.  
wasv.asn |  Assignment file for the Uniface Server. References in the urouter.asn file. For more information, see [wasv.asn](asv_asn.md "The wasv.asn file is a basic assignment file for the Web Application Server.").  
  
  1. Set test mode preferences, including your preferred Web browser:

     1. From the main menu, choose Utilities ► Preferences ► Test Mode.

     2. Set the field values as follows, then click OK: 

Test URL |  The default is: ` more information, see Test URL.  
---|---  
Test Browser |  Your preferred browser, for example:  `C:\Program Files\Internet Explorer\IEXPLORE.EXE` `C:\Program Files\Mozilla Firefox\firefox.exe`  
Show Server Page Dialog |  Selected. For more information, see [Show Server Page Dialog](Show_Server_Page_Dialog.md "Select this field if you want Uniface to display a dialog box in which to specify a URL before the server page is executed. This allows you to test an operation on the server page..").  
  
  2. If necessary, in Uniface startup group, click Start Tomcat Service to start the Tomcat Web server. 

By default, this is automatically started. If you modify the web.xml file, you need to stop and then start WRD for the change to take effect.

![Tip icon](../images/tip_icon.jpg)Tip: The Uniface testing environment uses default style sheets. If you modify these, restart the WRD, and then the Development Environment. They will be used in both the Development Environment and testing environment.

  3. Check that the WRD is running by entering the following URL:

`

This displays the Uniface Test Middleware Response page, showing the current WRD version information.

Figure 1. Uniface Test Middleware Response Page  
![Graphical content.](../images/WRD_VersionPage.png)

The servlet setting TESTABLE must be True, which it by default.For more information, see [TESTABLE](TESTABLE.md "Specifies whether the test page \(Uniface Test Middleware Response \) can be displayed.").

  4. Open a server page, compile it, and choose File ► Test.

A dialog box with the specified URL followed by the server page name appears:  

**Related Information**  

[Debugging in a Web Environment](Debugging_in_a_Web_environment.md "Debugging in a Web environment requires special techniques because there is no continuously running Uniface application to which the Uniface Debugger can be connected. For each HTTP request, Uniface starts an instance of the requested server page, and terminates it after the request is handled.")