[📋 Table of Contents](../toc.md)

---

# Configure the Uniface Router for Multiple Tomcat Engines

  1. Edit the urouter.asn file to define a Uniface Router for each Tomcat server. For example:
         
         [SERVERS]
         ; For Uniface WebApplication Server
         wasv1 = "UnifaceInstallDir\bin\userver.exe"
         wasv2 = "UnifaceInstallDir\bin\userver.exe"

  2. For each Tomcat server, modify the file  UnifaceInstallDir\common\webapps\uniface\WEB-INF\web.xml to point to the correct Uniface Router. Edit the MIDDLEWARE parameter of the WRD servlet; for example:
         
         <init-param>
         <param-name>MIDDLEWARE</param-name>
         <param-value>UV8:localhost+13001|Server1\userver|userver|wasv1</param-value>
         </init-param>