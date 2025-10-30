[📋 Table of Contents](../toc.md)

---

# Security Drivers for SMTP Authentication

Uniface provides security drivers for some SASL (Simple Authentication and Security Layer) mechanisms for SMTP authentication. You can create your own implementations of SASL authentication mechanisms using the Security Driver API. 

Security drivers are implementations of the Security Driver API and can be of two types:

  * Client/Server Security Driversencode and decode connect messages and message header data that are exchanged between the Uniface client and Uniface Router. 

  * Security Drivers for SMTP Authenticationnegotiate SMTP authentication via a Simple Authentication and Security Layer (SASL) mechanism. 

You can use the Security Driver API to create your own implementations of SASL authentication mechanisms. 

![Note icon](../images/note_icon.gif)Note: 

The C source files for the security drivers provided by Uniface are available as a sample on uniface.info.

Compiled libraries for the drivers are provided in the \common\bin (Windows) or /common/lib (Unix) directory of your Uniface installation.

## SASL

SASL provides a framework for authentication and data security, and allows the registration of such mechanisms. SASL mechanisms normally provide authentication and, optionally, session signing and encryption. 

  * Authentication verifies that somebody is who they say they are. This is normally achieved by exchanging messages in a predefined format and encryption between client and server. 

  * Session signing attaches a digital signature to a message to prove that the message was sent by the authenticated sender. 

  * Session encryption is a transformation that is applied to a message in such a way that only the intended recipient can easily retrieve the original message. 

Session signing and encryption are techniques that apply to the messages sent after an authenticated communication session has been established and may be negotiated during the authentication. 

![Note icon](../images/note_icon.gif)Note: The Security Driver API currently supports authentication, but not session signing and encryption.

Security drivers are designed to support ESMTP extensions. Currently, Uniface only supports extensions that initially exchange messages when a connection is established to an SMTP server. This message exchange normally implements an authentication process. 

Table 1. Supported ESMTP Extensions ESMTP Command and Keyword |  Description  
---|---  
AUTH LOGIN |  Basic login authentication Not very secure and does not support session signing and encryption.   
AUTH NTLM  |  SMTP authentication using the Microsoft NT LAN Manager protocol.  Improved, but not impervious, authentication; supports session signing and encryption.   
AUTH GSSAPI |  Specifies the use of the GSSAPI interface to negotiate the authentication protocol to use. Under Windows, this commonly results in the Kerberos authentication protocol. When it applies to Kerberos, it provides the strongest authentication method.  AUTH GSSAPI supports session signing and encryption.   
  
**Subtopics**

  * [Client/Server Security Drivers](ClientServerSecurityDriver.md)  
Client/server drivers handle aspects of networking security and login that are not handled by Uniface's default login behavior. A basic security driver is provided, which implements a Base64 encoding of sensitive data in message headers. You can create your own driver to provide the desired login functionality using the Security Driver API. 
  * [Security Drivers for SMTP Authentication](SMTP_SecurityDriver.md)  
Uniface provides security drivers for a some SASL (Simple Authentication and Security Layer) mechanisms for SMTP authentication. You can create your own implementations of SASL authentication mechanisms using the Security Driver API. 

**Related Information**  

[APIs: Security Driver](SecurityDriverAPIIntro.md "Uniface provides an API for creating custom client/server and SMTP security drivers. The API include files for the C compiler and libraries are provided in the Uniface\\3gl directory.")

[SMTP and POP3 Email](SMTP_POP3.md "Uniface provides support for sending and receving email using the SMTP and POP protocols.")

[Security Context for SMTP](SMTP_SecurityContext.md "A security context is the complete security environment required for a secure connection to a mail server.")