[📋 Table of Contents](../toc.md)

---

# LogonMail

Log on to the designated POP server with the specified user name and password. 

LogonMail(Server, UserName, Password)

## Parameters

Parameter | Type | Direction | Description  
---|---|---|---  
Server | string | IN | POP3 server name. The TCP/IP port used to log on to the server can be specified using the format:  Server+Port. If Port is not given, the default port number 110 is used.   
UserName | string | IN | ASCII string specifying the user name to log on as.   
Password | string | IN | ASCII string specifying the password for the user given in UserName.   
  
## Return Values

Table 1. Values Returned by LogonMail in $status Value  |  Description   
---|---  
0  | Success  
< 0  | Failure  
-2  |  Log on sequence failed due to invalid user name or password, or mailbox is already locked   
-3  |  Already logged on   
-5  |  Initialization error   
-9  |  Socket error, or incorrect server name   
  
## Example: Logging on to a POP3 Server

The LogonMail operations must be used in conjunction with an activate statement, along with reference to the UPOPMail signature that is required to use the mail integration functions: 

    activate "UPOPMail".LogonMail ("mailhost", "pzwarts", "guess");