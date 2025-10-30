[📋 Table of Contents](../toc.md)

---

# Uniface 9.4: Uniface Product Integration

Uniface 9.4 integrated several Uniface products into a single application suite. However, Uniface Flow and Uniface View are no longer delivered in Uniface 9. Changes made to the directory structure and configuration still apply.

Table 1. New Features and Changes in Uniface 9.4 Change |  Impact |  More Information  
---|---|---  
Enhanced installation from single media |  The installation program has been enhanced. You can now specify the service names and port numbers of the Uniface Router and Tomcat Web Server. This enables you to avoid conflicts with existing services and servers in your environment. |  Uniface Installer for Windows [Installing Uniface on Windows](InstallingUnifaceAPS_Windows.md)  
Changes in installation directory structure and configuration |  The directory structure for the Uniface installation has been changed.  Common resources are located in the common subdirectory. Uniface development and testing resources are located in the uniface subdirectory.  On Windows, the default location for user data was changed. It is now C:\Users\UserAccount\Documents\Uniface Version. Both the common and uniface directories have an \adm subdirectory containing configuration files. A new command line switch is used in the startup command to specify the \adm directory to use |  Uniface Directory Structure [/adm](adm.md "Specify the directory where the application's configuration files are located")  
New USYS path logicals for use in file redirections |  New USYS logicals can be used as a prefix in a path specification in Proc or in an assignment file:  In addition, you can define your own USYS path logicals. Any setting beginning with USYS can be used as a prefix in a path specification in Proc or in an assignment file.  |  USYS Path Logicals  
Multiple \webapps directories containing Web applications for the Uniface applications. |  The installation features a single Tomcat web server that can be used for testing purposes for all Uniface products. It is located in \common\Tomcat, and has a \webapps subdirectory that contains some standard web applications. The uniface\webapps directory contains the web application files required for the pre-configured web application server used for testing Uniface web applications.  If you need to create or edit files to be served by Tomcat, they must be added to the correct directory, and the Uniface Router must to be configured to find them. You can use the new USYS path logicals to direct files to the correct location in assignment files.  For example, if you are importing or exporting WSDL files for Web services, you can direct the files to the \uniface\webapps directory: 

     ;assignment file
    [FILES]
    *.wsdl		usysuniface:webapps\uniface\WEB-INF\wsdl\*.wsdl

|  [Apache Tomcat](ApacheTomcat.md "Apache Tomcat is an open-source HTTP web server and servlet engine. It is delivered with Uniface as part of both its development and deployment installation suites.")