[📋 Table of Contents](../toc.md)

---

# Security Drivers for SMTP Authentication

Uniface provides security drivers for a some SASL (Simple Authentication and Security Layer) mechanisms for SMTP authentication. You can create your own implementations of SASL authentication mechanisms using the Security Driver API. 

The Uniface UPOPMAIL component provides operations for sending and receiving mail using the SMTP and POP3 protocols respectively. These protocols support an AUTH command, which must be followed by a keyword that specifies a SASL mechanism.

There are currently over 20 SASL mechanisms registered for use; Uniface only provides implementations of some of these mechanisms. The following security drivers are provided:

  * SMTP AUTH LOGIN Security Driver

  * SMTP AUTH NTLM Security Driver

  * SMTP SSPI Security Driver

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

  * Using SMTP Security Drivers  

  * [SMTP AUTH LOGIN Security Driver](SMTPAuthLoginSecurityDriver.md)  
The Uniface AUTH LOGIN security driver provides SMTP authentication using basic authentication. 
  * [SMTP AUTH NTLM Security Driver](SMTPAuthNTLMSecurityDriver.md)  
The Uniface AUTH NTLM security driver provides SMTP authentication using the Microsoft NT LAN Manager protocol. 
  * [SMTP SSPI Security Driver](SMTPAuthSSPISecurityDriver.md)  
The Uniface SSPI security driver is a Windows-specific driver that enables you to use the NTLM or Kerberos protocols for SMTP authentication. The driver uses the Windows Security Support Provider Interface (SSPI).
  * [Implementing an SMTP Security Driver](ImplementSMTPDriver.md)  
You can implement a custom SMTP security driver using the Security Driver API.

**Related Information**  

[Implementing an SMTP Security Driver](ImplementSMTPDriver.md "You can implement a custom SMTP security driver using the Security Driver API.")

[Security Context for SMTP](SMTP_SecurityContext.md "A security context is the complete security environment required for a secure connection to a mail server.")

[APIs: Security Driver](SecurityDriverAPIIntro.md "Uniface provides an API for creating custom client/server and SMTP security drivers. The API include files for the C compiler and libraries are provided in the Uniface\\3gl directory.")