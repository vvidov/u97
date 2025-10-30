[📋 Table of Contents](../toc.md)

---

# SMTP AUTH LOGIN Security Driver

The Uniface AUTH LOGIN security driver provides SMTP authentication using basic authentication. 

activate "UPOPMAIL".SetSecurity(SetProperties, DriverParameters)

activate "UPOPMAIL".GetSecurity(DriverNumber, GetProperties, RuntimeInfo) 

## Arguments

  * SetPropertiesUniface list with the following syntax: 

"SMTP=UAuthLoginSMTP {;USE=MAND | OPT "}

  * DriverParametersUniface list containing driver-specific parameters that are used during authentication. 

  * DriverNumbernumber of the driver in the security context; usually 1.

  * GetPropertiesmust contain the string "SMTP=" and returns the SetProperties string as used in the SetSecurity operation. 

  * RuntimeInfoUniface list containing information provided by Uniface. The AUTH LOGIN driver does not provide extra runtime information. 

For more information, see [SetSecurity](SetSecurity.md "Defines a driver for the security context for sending mail messages to an SMTP server.") and [GetSecurity](GetSecurity.md "Returns information about the security drivers that make up the current security context.")..

## Driver Parameters

Table 1. LOGIN ParametersKeyword | Allowed Values | Description  
---|---|---  
USER | User | User name to use for the login. Mandatory.  For Windows, this may need to be in the form Domain\User  
PASSWORD | Password | Password to use for the login. Mandatory.   
  
## Assignment File

To use this driver, the assignment file must contain the following entry: 

     [USER_3GL]
    Location\uauthlogin(UAuthLoginSMTP)

## Description

A Uniface AUTH LOGIN security driver is provided as uauthlogin in \common\bin Windows) or /common/lib (Unix).

To create your own security driver, us the Security Driver API. For more information, see [APIs: Security Driver](SecurityDriverAPIIntro.md "Uniface provides an API for creating custom client/server and SMTP security drivers. The API include files for the C compiler and libraries are provided in the Uniface\\3gl directory.").

**Related Information**  

[SetSecurity](SetSecurity.md "Defines a driver for the security context for sending mail messages to an SMTP server.")

[GetSecurity](GetSecurity.md "Returns information about the security drivers that make up the current security context.")

[[USER_3GL]](USER_3GL_D79F549DEBB80ED75C694906D46F5ACD.html "Assignments in the section \[USER_3GL\] specify the Uniface 3GL extensions to be made available to Uniface.")