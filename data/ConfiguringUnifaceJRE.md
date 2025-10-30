[📋 Table of Contents](../toc.md)

---

# Configuring Uniface to Use a Specific JRE

You can configure Uniface to use a different Java Runtime Environment (JRE) than the one selected during installation.

To manually configure Uniface to use a specific JRE:

  1. Stop Uniface and the Tomcat web server, if they are running. 

On Windows, choose Web Server ► Stop Tomcat Service from the Uniface program group.

  2. Edit the service.bat file located in UnifaceInstall\common\tomcat\bin, and set the JAVA_HOME variable to the location of your Java installation's JRE directory:

![Note icon](../images/note_icon.gif)Note: The JRE used by Tomcat must be version 1.5 or higher; otherwise the Tomcat service will not start.

For example:
         
         @echo off
         chcp 1252
         set CATALINA_HOME=D:\Uniface 9.6.05\common\tomcat
         ;set JAVA_HOME=D:\Uniface 9.6.05\common
         set JAVA_HOME=C:\Progra~1\Java\jre1.6.0_12

  3. Specify the location of the jvm.dll in the [ USER_3GL] section of the usys.asn file, located in UnifaceInstall\common.

For example:
         
         [USER_3GL]
         ;D:\Uniface 9.6.05\common\jre\bin\client\jvm.dll(JNI_CreateJavaVM)
         C:\Progra~1\Java\jre1.6.0_12\bin\client\jvm.dll(JNI_CreateJavaVM)

  4. Rerun services.bat to use the JRE.

  5. Restart Tomcat, then restart Uniface.