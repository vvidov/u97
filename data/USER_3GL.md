[📋 Table of Contents](../toc.md)

---

# [USER_3GL]

Assignments in the section [USER_3GL] specify the Uniface 3GL extensions to be made available to Uniface.

DynamicLibrary {/preload} {(Function1, ... , Functionn)}

## Arguments

  * DynamicLibrary is the library name

  * /preload specifies that the library should be loaded at Uniface startup

  * Function is the function name to be made available to Uniface

## Description

By default, the [USER_3GL] section lists the jvm.dll, which is required for Java call-in and XML parsing. In the default installation, this points to the JRE installed by Uniface. You can change this to point to an existing JRE installation. For example:

     [USER_3GL]
    ;D:\Uniface\common\jre\bin\client\jvm.dll(JNI_CreateJavaVM)
    C:\Progra~1\Java\jre1.6.0_12\bin\client\jvm.dll(JNI_CreateJavaVM)

The following example assignment file specifies the UDDE dynamic link library, which is required for DDE support on Microsoft Windows:

     [USER_3GL]
    D:\Uniface\common\jre\bin\client\jvm.dll(JNI_CreateJavaVM)
    D:\Uniface\common\bin\udde.dll /preload 

**Related Information**  

[Assignment Settings](Assignments.md "An assignment setting is a setting or definition in an assignment file that determines one aspect of the behavior or environment of a Uniface application. Assignment settings can specify the location of application resources and servers, set environment variables, define application logicals, and set Uniface system settings to influence runtime behavior.")

[Specifying Libraries and Functions](The_USER_3GL_section.md "The \[USER_3GL\] section of the assignment file describes 3GL shared libraries and/or functions that will be called by your Uniface application.")

[Configuring Uniface to Use a Specific JRE](ConfiguringUnifaceJRE.md "You can configure Uniface to use a different Java Runtime Environment \(JRE\) than the one selected during installation.")

[Enable DDE Support](enableDDESupport.md)