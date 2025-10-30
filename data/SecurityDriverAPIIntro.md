[📋 Table of Contents](../toc.md)

---

# APIs: Security Driver

Uniface provides an API for creating custom client/server and SMTP security drivers. The API include files for the C compiler and libraries are provided in the Uniface\3gl directory. 

Depending on the API being used, one or more of these files will be required for compiling. All of the libraries can be specified to the linker. The following C include files provide the API definitions, as well as some useful utility functions: 

  * InstallDir\3gl\include\zsecdrv.hgeneric Security Driver API definitions

  * InstallDir\3gl\include\unienc.hencryption functions for encoding and decoding data using commonly-used encryption algorithms, including Base64, DES (Data Encryption Standard), MD4, MD5, and HMAC (Message Authentication using Keyed Hashing).

  * InstallDir\3gl\usmtpsecsub.hutility function definitions for manipulating lists and parsing replies from SMTP servers; not required for client/server security drivers

To help in compiling and linking, Uniface also provides makefile.inc, and on VMS, a command file called cclink.com. These files contain the basic compile and link commands and qualifiers used to build Uniface on that platform. Optionally a symbol defining the platform libraries used in linking Uniface is also provided. Please examine these files carefully when considering how to compile and link your own code. For more information, see [3GL Compile and Link Commands](Compile_and_link_commands_Intro.md "Compile and link commands are provided for each platform supported by Uniface.").

To use the Security Driver API, include at least the zsecdrv.h file, and specify a single function to server as an entry point for the driver. The entry point takes a structure parameter USecDrv for exchanging information with the caller of the driver. 

The driver must perform the action requested of it, as defined by the Function member of the USecDrv structure. 

Macros should be used to specify or determine the functionality provided by the driver when using the USEC_DRVINFO function.

**Subtopics**

  * Security Driver Entry Point  
A customized security driver must include the zsecdrv.h and specify a function to serve as an entry point for the driver. Depending on the type of security driver, other definition files should also be included.
  * Security Driver Control Structure (USecDrv)  
The security driver control structure is used to exchange information between the driver and the caller.
  * Security Driver Functions  
A security driver must perform the action requested of it, as defined by the Function member of the USecDrv structure. Some actions are applicable to both client/server and SMTP security drivers, others are specific to one or the other.
  * [Security Driver Macros](FlagsAndMacros.md)  
The USEC_DRVINFO function sets a number of bits in the Flags1 member of the supplied structure uSecDrv. In the C language, these must be set and read using macros. 
  * [Buffer Management for SMTP Security Drivers](BufferManagementForSMTPSecurityDrivers.md)  
When establishing or removing a security context, drivers prepare messages and receive replies of varying lengths. The caller provides static buffers for input and output, which the driver can use. 
  * [Flow of Calls to the SMTP Security Driver API](CallingSMTPSecurityServer.md)  
Calls to an SMTP security driver are issued by operations on the Uniface UPOPMAIL component. These have an equivalent 3GL implementation which handles the actual call.
  * SMTP Utility Functions  
The SMTP utility functions enable you to manipulate lists and parse replies from SMTP servers; they are not required for client/server security drivers. 
  * [3GL Encryption Functions](EncryptionFunctions.md)  
The encryption functions used by the security driver are delivered with the Uniface 3GL libraries.

**Related Information**  

Security Drivers for SMTP Authentication

[Implementing a Client/Server Security Driver](Creating_a_custom_security_driver_using_the_samples.md "You can implement a custom client/server security driver using the Security Driver API.")

[Implementing an SMTP Security Driver](ImplementSMTPDriver.md "You can implement a custom SMTP security driver using the Security Driver API.")

[C, C++, and Other 3GLs](Integration_with_3GL_Intro.md "Uniface provides an API that makes it possible to integrate Uniface applications and programs created in 3GL programming languages such as C, C++, Visual Basic, Cobol, Fortran, and Pascal.")