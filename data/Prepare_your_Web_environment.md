[📋 Table of Contents](../toc.md)

---

#  Creating and Deploying a Web Application WAR File

In the web server, deploy the web resources used by the Uniface web application.

## Before You Begin

If you deploy using a .war, you need the Java J2EE installed.

Web applications require that some resources, such as images, cascading style sheets, static HTML pages or other documents, be available in the web server itself, not via the Uniface Server. 

These web resources can be deployed as directory, or as a web archive file (.war). A WAR file can only be used for a standalone web application, which includes the /WEB-INF directory containing the web.xml file with the Uniface servlet definitions and configuration. 

During development, it is usual to deploy to a directory, because it is easy to update individual files. Using WAR files, you must regenerate and redeploy the entire WAR file. In a production environment, it is usually easier to deploy a single WAR file than update multiple files. 

The web server treats the directory or .war file as a virtual root (also known as _web site_ , _virtual root_ , or _document root_). Any files that are outside of the virtual root are unavailable to the application. All references to files in server pages to these files are assumed to be relative to the virtual root. Hard-coded paths, such as D:\myresources\css, cannot be accessed by the web server.

  1. Create a physical directory to contain the web resource files and directories that need to be available in the virtual root. 

For example, in the default Tomcat installation, create the directory mywebapp in UnifaceInstallDir/common/tomcat/webapps/.

  2. Copy the /common and /css directories from UnifaceInstallDir/uniface/webapps/ for Uniface functionality and style sheets.

  3. Create or copy any subdirectories and any other files that the application requires into this directory. 

  4. Package these files into a .war file:

     1. Create a WEB-INF subdirectory, and copy the Uniface web.xml file into it. 

     2. Edit the web.xml file to suit your application and web environment. For more information, see [Configuring the Uniface Web Application Server](configuringTheWASV.md "The Uniface Web Application Server \(WASV\) is automatically configured to work with the default Apache Tomcat web server, so you only need to perform this task if you are creating your own web deployment environment, or customizing the existing configuration.").

Ensure that the WRD servlets parameter UseRunPrefix is set to False. This is the default. 

Do not use the servlet parameters ERRORDIR, RESOURCEDIR, and WEBAPPURL.

     3. Create a web application archive file (.war file) using the following command syntax: 

jar -cf WebApplication.war -C WebApplication

For example:
            
            jar -cf mywebapp.war -C D:\mywebapp

  5. In the web server, define the application and its virtual root, or deploy the .war file, according to the web server documentation. 

  6. If required, modify the $WEB_CODE_BASE setting in the assignment file of the Uniface Web Application Server.

By default, this is the wasv.asn file located in UnifaceInstallDir/uniface/adm.

This setting is applicable only in applications that use static server pages and that use the Java applet for browser-side syntax checking.

The default location of this applet is the common directory. If you want to change this location, modify the $WEB_CODE_BASE assignment setting, which is used by the WASV to generate the correct applet tags in the HTML.

**Related Information**  

[Configuring a Web Server for Uniface Applications](configuringWebServerForUniface.md "Uniface automatically installs the Apache Tomcat HTTP Server and servlet engine, which can be used to test and deploy Uniface web applications and web services. However, you can use any Web server capable of connecting to a servlet engine that is compliant with the 2.3 or 3.0 Java servlet specification.")

UseRunPrefix

[$WEB_CODE_BASE](WEB_CODEBASE.md "Specify the location of the web syntax applet files.")