[📋 Table of Contents](../toc.md)

---

# UCHANGEPWD

Changes a network password. 

operation UCHANGEPWD

params

string PathDesc   : IN

string NewPassword   : IN

string AuthInfo   : OUT

numeric Status   : OUT

endparams

end ; UCHANGEPWD

where: 

  * PathDescriptionis the full network path using the syntax for an assignment file path setting. For example: 

TCP:NETHOST|USER+DOMAIN|PASSWORD|PSV

The path should use the current password, not the new password contained in NewPassword. 

  * NewPasswordis the new network password. 

  * AuthInfois the message returned by the server. 

  * Statusindicates whether an error has occurred. 

## Return Values

Table 1. Values returned by Status and AuthInfo Status  |  AuthInfo  |  Description   
---|---|---  
-1  |  Empty  | _Error_ this situation commonly occurs when a connection cannot be established with the server.   
0  |  Empty  | _Success_ the request is authorized by the server.   
1  |  Contains messages from server  | _Error_ this situation commonly occurs when a connection is established with the server, but the user name and password combination is not recognized.   
2  |  Contains messages from server  | _Success_ the request is authorized by the server, and the server has returned additional information, such as: "_Your password is due to expire. Please change your password._ "   
  
## Description

UCHANGEPWD submits a new password and an existing path to a server, and requests the server to change the password for the given path. 

**Related Information**  

[[PATHS]](_PATHS__B0236B10C625722C3F49EB784E470F60.html "Settings in the \[PATHS\] section direct paths to DBMS, network, or GUI connectors. Path assignments can include path-to-connector assignments and path-to-path assignments.")

[[XLOGIN]](_XLOGIN__84A7E753A4AAC9FB0FE82B5C77ED4C1F.html "The \[XLOGIN\] section specifies the network paths that require extended login.")

Change Password

Logon Information

Log On

[activate](activate.md "Starts an operation on a specified component.")