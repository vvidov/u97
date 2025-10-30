[📋 Table of Contents](../toc.md)

---

# LogonSMTP

Log on to the designated SMTP server. 

LogonSMTP(SMTPServer, UserName, Password)

## Parameters

Parameter | Type | Direction | Description  
---|---|---|---  
SMTPServer | string | IN | SMTP server that will be used to send email. The port that the SMTP server is listening on can be specified, using the format: SMTPServer+Port. If Port is not given, the default port number of 25 is used. The maximum size of this parameter is 1024 bytes.   
UserName | string | IN | Not used.  
Password | string | IN | Not used.   
  
## Return Values

Table 1. Values Returned by LogonSMTP in $status Value  |  Description   
---|---  
0  | Success  
< 0  | Failure  
-2  | UserName or Password is specified  
-3  | Already logged on  
-7 | SMTP server does not support security driver functionality  
-8  | Security context could not be established. Either the DriverParameters argument of the SetSecurity operation contained invalid keywords or data, or some protocol error occurred with the SMTP server.   
-9 | Network problems or invalid server name  
  
## Description

The LogonSMTP operation is used to log on to the designated SMTP server, leaving the connection open so subsequent, multiple SendMail operations do not open and close the connection for each mail. After you perform LogonSMTP, the Server parameter in subsequent SendMail operations is ignored and the connection remains open.

After all mails have been sent, use LogoffSMTP to close the connection. 

## Used After SetSecurity

If a security context has been defined by SetSecurity, the LogonSMTP operation tries to establish that context. If it is successful, the security context is locked until a LogoffSMTP call is performed. If the LogonSMTP fails, the security context can be in one of two states depending on the failure. 

If the operation discovers that the drivers functionality is not supported (-7), or if the security context could not be established (-8), the connection to the SMTP server is closed, but the security context is not removed. If desired, it can be used against another SMTP server. However it is as if there had been successful LogonSMTP and LogoffSMTP calls, and the next call to SetSecurity establishes a completely new security context. 

For any other error, it is as if no LogonSMTP call had been done and the next call to SetSecurity appends the security driver to the security context. 

The following example opens the connection to the SMTP server, performs a number of SendMail operations (ignoring the server parameter), then finally closes the connection to the SMTP server.

    activate "UPOPMAIL".logonsmtp(smtpserver, "", "")
    activate "UPOPMAIL".sendmail("", header, body, attr, 0)
    ...
    activate "UPOPMAIL".logoffsmtp()

**Related Information**  

UPOPMAIL

[LogoffSMTP](LogoffSMTP.md "Log off the SMTP server.")

SendMail

SetSecurity

[GetSecurity](GetSecurity.md "Returns information about the security drivers that make up the current security context.")