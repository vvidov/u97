[📋 Table of Contents](../toc.md)

---

# UAUTHINFO

Handles extended logon requests. 

operation UAUTHINFO

params

string PathDescription : IN

string AuthInfo : OUT

numeric Status : OUT

endparams

end

where: 

  * PathDescriptionis the full network path using the syntax for an assignment file path setting. The path must also be included in the [XLOGIN] section in the assignment file. For example: 

TCP:NETHOST|USER+DOMAIN|PASSWORD|PSV

  * AuthInfois the message returned by the server. 

  * Statusindicates whether an error has occurred, and whether logon is successful. 

## Return Values

Table 1. Values returned by Status and AuthInfo Status  |  AuthInfo  |  Description   
---|---|---  
-1  |  Empty  | _Error_ this situation commonly occurs when a connection cannot be established with the server.   
0  |  Empty  | _Success_ the request is authorized by the server.   
1  |  Contains messages from server  | _Error_ this situation commonly occurs when a connection is established with the server, but the user name and password combination is not recognized.   
2  |  Contains messages from server  | _Success_ the request is authorized by the server, and the server has returned additional information, such as: "_Your password is due to expire. Please change your password._ "   
  
## Description

This operation submits a logon path to a server and returns user authorization messages from the server. 

**Related Information**  

[[PATHS]](_PATHS__B0236B10C625722C3F49EB784E470F60.html "Settings in the \[PATHS\] section direct paths to DBMS, network, or GUI connectors. Path assignments can include path-to-connector assignments and path-to-path assignments.")

[[XLOGIN]](_XLOGIN__84A7E753A4AAC9FB0FE82B5C77ED4C1F.html "The \[XLOGIN\] section specifies the network paths that require extended login.")

Change Password

Log On

Logon Information

[activate](activate.md "Starts an operation on a specified component.")