[📋 Table of Contents](../toc.md)

---

# Configuring the Tomcat SecurityManager

By default, the Apache Tomcat web server delivered with Uniface is installed with the SecurityManager enabled, which protects the web server from untrusted applets running in the browser. 

When using the Tomcat web server to deploy a Uniface application, the SecurityManager should be correctly configured and enabled. For more information, see the Apache Tomcat documentation (Security Manager HOW-TO).

However, if you are running Tomcat only in a local environment for testing Uniface applications, you may choose to run it without the SecurityManager.

  1. To configure the SecurityManager:

     1. Edit the file catalina.policy located in UnifaceInstallDir/common/tomcat/conf/ directory.

For more information, see the Apache Tomcat web site:Configuring Tomcat With A SecurityManager

     2. Stop and restart Tomcat using the shortcuts in the Web server folder of the Uniface program group.

  2. To disable the SecurityManager:

     1. Edit the file UnifaceInstallDir/common/tomcat/bin/service.bat and comment out the line with java.security.manager

     2. From the command line, remove the Tomcat service: 

`service.bat remove `

     3. From the command line, reinstall the service without the security manager:

`service.bat install`