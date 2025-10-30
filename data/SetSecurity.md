[📋 Table of Contents](../toc.md)

---

# SetSecurity

Defines a driver for the security context for sending mail messages to an SMTP server. 

SetSecurity(Properties, DriverParameters)

## Parameters

Parameter |  Type |  Direction |  Description  
---|---|---|---  
Properties |  string |  IN |  Uniface list (GOLD ; used as separator) with the following syntax:  "SMTP=EntryPointFunction {;USE=MAND | OPT "} Maximum size is 255 bytes.  If this parameter contains only "SMTP=", the security context is removed.   
SMTP= |  Specifies the function that implements the SMTP security driver and establishes a security context for the SMTP connection. The keyword can be upper or lowercase, the function name is case sensitive.  For the security drivers provided by Uniface, this can be: UAuthLoginSMTP, UAuthNTLMSMTP, or UAuthSSPISMTP.  
USE= |  Indicates whether use of this driver is mandatory or optional. The keyword and values may be upper or lower case.  MANDmandatory (default); if the server does not support it, an error must be returned.  OPToptional; if not supported, no error is returned and the driver is not used.  
DriverParameters |  string |  IN |  Uniface list (GOLD ; used as separator) containing driver-specific parameters that are used during authentication. These normally include: "user=UserName;password=Password {;OtherParameters}" Maximum size is 1023 bytes. For information on specific driver parameters, consult the security driver documentation. For the security drivers provided by Uniface, see SMTP AUTH LOGIN Security Driver, SMTP AUTH NTLM Security Driver, and SMTP SSPI Security Driver.  
  
## Return Values

Table 1. Value Returned by $status Value |  Meaning  
---|---  
0 |  Success   
-1 |  Security driver initialization error   
-2 |  Invalid properties keyword or value   
-3 |  Not allowed to change context in a connection lifetime   
-4 |  Could not get access to Uniface   
-5 |  Could not find entry point function   
-6 |  Memory allocation error   
  
## Use

The SetSecurity operation can be used to add security drivers to a security context or to remove the context completely. It can only be called before the LogonSMTP or SendMail operations, or after a call to LogoffSMTP or SendMail. 

## Description

Security drivers support ESMTP extensions, which perform an initial exchange of messages when a connection is established to an SMTP server. This exchange of messages normally implements an authentication process, which determines whether this user is allowed to use the server. Uniface provides several SMTP security drivers that implement different authentication protocols. For more information, see Security Drivers for SMTP Authentication.

The SetSecurity operation adds a security driver to the security context of a particular connection to an SMTP server, for the connection's lifetime. Each subsequent call to SetSecurity adds a security driver to the context. For more information, see Security Context for SMTP.

![Note icon](../images/note_icon.gif)Note: As the programmer, it is your responsibility to ensure that the context that is established is valid. 

A connection lifetime is the duration of one SendMail call or the time between a LogonSMTP and a LogoffSMTP call. The SetSecurity operation must be called before a connection lifetime and applies to all subsequent connections made using that UPOPMAIL instance. There is no need to call SetSecurity before each LogonSMTP call. 

After a connection lifetime, calls to SetSecurity create a completely new security context. There is no need to explicitly remove the previous context first. If you wish to remove an existing context from an instance. call SetSecurity(SMTP=",").

Calling SetSecurity during a connection lifetime returns an error. If a call to SetSecurity fails, the previously established security context remains in the same state that it was before the error occurred. 

The SetSecurity operation can be called more than once, creating a queue of security drivers for use with the LogonSMTP and SendMail operations. Each security driver is called in turn to establish the security context when a new connection is created to the SMTP server. 

To remove all security mechanisms, call the SetSecurity operation with no driver details, that is the DriverProperties string contains "SMTP=". 

Security drivers must be declared in the [USER_3GL] section of the application assignment file .

For examples of how SetSecurity can be used, see Using SMTP Security Drivers . 

**Related Information**  

[GetSecurity](GetSecurity.md "Returns information about the security drivers that make up the current security context.")

Security Context for SMTP

Using SMTP Security Drivers