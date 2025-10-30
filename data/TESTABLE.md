[📋 Table of Contents](../toc.md)

---

# TESTABLE

Specifies whether the test page (Uniface Test Middleware Response ) can be displayed. 

## Values

  * TRUEgenerates the test page containing version information about the current WRD.

  * FALSEdisplays an error page. An activate error -50 is returned, as for any other request for a nonexistent server page. This is the default.

## Description

You can use this setting when configuring the web server (or servlet engine) to run the WRD, to confirm that the web server is able to connect to Uniface.

Once the WRD is confirmed to be running, you can set TESTABLE to FALSE or remove it completely, so that the version information is not accessible.

## Example: Using TESTABLE

Set TESTABLE to true. 

    <init-param>
       <param-name>TESTABLE</param-name>
       <param-value>true</param-value>
    </init-param>

After restarting the web server (to pick up the new value of the setting), enter the URL for the test page:

  * If the servlet setting USERUNPREFIX is false (default): 

  * If the servlet setting USERUNPREFIX is true: 

Figure 1. Uniface Test Middleware Response Page  
![Graphical content.](../images/WRD_VersionPage.png)

**Related Information**  

web.xml

UseRunPrefix