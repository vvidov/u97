[📋 Table of Contents](../toc.md)

---

# Java Runtime Environment

Uniface uses the Java Runtime Environment (JRE) for selected functionality, including running Java servlets for Uniface web applications, parsing XML, and for Java call-in.

During installation, you can choose to install the JRE provided with Uniface or you can have Uniface use an existing JRE installation. The installer configures Uniface to use the jvm.dll provided by the specified JRE, and sets the JAVA_HOME variable of the Apache Tomcat web server to the selected JRE location. 

**Related Information**  

[Configuring Uniface to Use a Specific JRE](ConfiguringUnifaceJRE.md "You can configure Uniface to use a different Java Runtime Environment \(JRE\) than the one selected during installation.")