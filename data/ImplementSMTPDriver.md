[📋 Table of Contents](../toc.md)

---

# Implementing an SMTP Security Driver

You can implement a custom SMTP security driver using the Security Driver API.

Table 1. SMTP Security Driver Files. 

Files are located in InstallDir\uniface\3gl\include unless otherwise indicated.

Source File |  Description  
---|---  
zsecdrv.h |  Generic Security Driver API  
usmtpsecsub.h |  SMTP driver utility functions  
uauthloginsmtp.mk |  Make file for the AUTH LOGIN security driver  
uauthntlmsmtp.h uauthntlmsmtp.mk |  Make files for the AUTH NTML security driver  
uauthsspismtp.mk |  Make file for the SSPI security driver  
|   
  
![Note icon](../images/note_icon.gif)Note: 

The C source files for the security drivers provided by Uniface are available as a sample on uniface.info.

Compiled libraries for the drivers are provided in the \common\bin (Windows) or /common/lib (Unix) directory of your Uniface installation.

You can write your own security driver in any language that supports creating a shared library or DLL. 

To implement your own SMTP driver:

  1. Ensure that you understand the way the SMTP driver works, including security context, the use of buffers, and the flow of API calls.

For more information, see Security Context for SMTP, [Buffer Management for SMTP Security Drivers](BufferManagementForSMTPSecurityDrivers.md "When establishing or removing a security context, drivers prepare messages and receive replies of varying lengths. The caller provides static buffers for input and output, which the driver can use."), and [Flow of Calls to the SMTP Security Driver API](CallingSMTPSecurityServer.md "Calls to an SMTP security driver are issued by operations on the Uniface UPOPMAIL component. These have an equivalent 3GL implementation which handles the actual call.").

  2. Include the definitions provided by the API in your source file. For more information, see APIs: Security Driver.

  3. Compile the source into a standard shared library for your platform, where the entry point function is an exported function that may be called. Refer to one of the sample make files provided. 

  4. Enable the security driver by declaring the entry point of the driver in the [[USER_3GL]](USER_3GL_D79F549DEBB80ED75C694906D46F5ACD.html "Assignments in the section \[USER_3GL\] specify the Uniface 3GL extensions to be made available to Uniface.") section of the application assignment file.

For example, for Microsoft Windows:
         
         [USER_3GL]
         c:\uniface\bin\mysmtpsecdrv(MySMTPSecDrv)

**Related Information**  

Support for 3GL Languages