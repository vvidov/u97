[📋 Table of Contents](../toc.md)

---

# Configure Java Call-In

A Java program is a collection of compiled Java classes that are executed by a Java Virtual Machine (JVM), which is normally delivered as part of the Java Runtime Environment (JRE). 

The JVM includes the Java Native Interface (JNI) for Java implementations based on Sun Java to call a native routine from Java. Using these interfaces, it is possible to call C and C++ routines from Java. 

Uniface includes three .dll files (located in the UnifaceInstallDir\common\bin directory) to provide these facilitiesujcig20.dll, ujci20.dll, and ujni10.dll.

Uniface supports the JVM from Sun Microsystems. Uniface Java call-in functionality is currently available only on Microsoft Windows platforms. 

To configure Java call-in: 

  1. Install Sun Microsystems Java Developer Kit (JDK) v1.3 (or higher) and add the JDK \bin directory to your environment variable PATH setting.

  2. Ensure that your PATH setting points to your Uniface installations \bin directory, and that your CLASSPATH setting points to the ujci20.jar file in the Uniface \bin directory.

  3. Ensure that the location of the jvm.dll is specified in the [USER_3GL section] of the usys.asn file.