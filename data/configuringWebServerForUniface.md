[📋 Table of Contents](../toc.md)

---

# Configuring a Web Server for Uniface Applications

Uniface automatically installs the Apache Tomcat HTTP Server and servlet engine, which can be used to test and deploy Uniface web applications and web services. However, you can use any Web server capable of connecting to a servlet engine that is compliant with the 2.3 or 3.0 Java servlet specification.

You need to configure your web server to run the Java servlets provided by Uniface. Most J2EE web servers have an administrator console or other tools for configuring the servlet engine and deploying applications. Servlet definitions and parameters may be specified in an ASCII file or through a GUI, depending on the servlet engine. For details, refer to the documentation of your Web server and servlet engine. The following instructions are general guidelines.

![Tip icon](../images/tip_icon.jpg)Tip: Get the values you need to define the servlets in your environment from the web.xml file in UnifaceInstallDir/uniface/webapps/uniface/WEB-INF.

To configure a servlet engine to use the Uniface servlets:

  1. Using the web server tools, provide the location of the servlet jar file wrd.jar. This is located in UnifaceInstallDir/common/tomcat/common/lib.

The Java Virtual Machine must know where the servlet .jar file is located. This information is normally provided in the CLASSPATH environment variable, but some servlet engines provide their own way to specify the location. 

  2. Define the servlets in an ASCII file or through a GUI, depending on the servlet engine. 

The servlet engine must know that the servlet exists. 

  3. Edit the servlet parameters for each servlet. 

The default values are available in web.xml but you can set others. For more information, see Configuration Settings: Uniface Servlet. 

     1. Ensure that the MIDDLEWARE parameter of each servlet is set, providing the server name, and the name and password used to run the Uniface Server process. For example:
            
            <init-param>
              <param-name>MIDDLEWARE</param-name>
              <param-value>UV8:firefly.nl.myorg.com|userver|userver|wasv</param-value>
            </init-param>

     2. Optionally, set the TESTABLE servlet parameter to true. For example:
            
            <init-param>
               <param-name>TESTABLE</param-name>
               <param-value>true</param-value>
            </init-param>

This setting makes it possible to display a test page to confirm that the servlet is running.

![Note icon](../images/note_icon.gif)Note: This should only be set to true during configuration and testing. In a production environment, it should be removed or set to false.

  4. Stop and restart the web server to have the new servlets and settings take effect.

  5. Test that the web server can connect to Uniface. 

For example, if the TESTABLE servlet parameter is true, you can enter the URL of the Uniface test page (Uniface Test Middleware Response): 

     * If the servlet setting USERUNPREFIX is false (default): 

     * If the servlet setting USERUNPREFIX is true: 

For example: 

The test page should be displayed, providing the WRD version number, the minimum Java Servlet API required, the Uniface build name and date.

Figure 1. Uniface Test Middleware Response Page  
![Graphical content.](../images/WRD_VersionPage.png)

If this page is not displayed, there is likely to be a problem with the configuration. For troubleshooting assistance, see the Uniface WRD Configuration Errors for your platform (Windows or Unix).

If this page is displayed correctly, remove the TESTABLE servlet setting from the web.xml file, then stop and restart the web server. 

**Related Information**  

[Configuring the Uniface Web Application Server](configuringTheWASV.md "The Uniface Web Application Server \(WASV\) is automatically configured to work with the default Apache Tomcat web server, so you only need to perform this task if you are creating your own web deployment environment, or customizing the existing configuration.")

Uniface WRD Configuration Errors on Microsoft Windows

Uniface WRD Configuration Errors on Unix

wrd.jar