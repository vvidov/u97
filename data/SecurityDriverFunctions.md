[📋 Table of Contents](../toc.md)

---

# Security Driver Functions

A security driver must perform the action requested of it, as defined by the Function member of the USecDrv structure. Some actions are applicable to both client/server and SMTP security drivers, others are specific to one or the other.

Table 1. Actions Specified by the Function MemberFunction | Description | Client/Server | SMTP  
---|---|---|---  
USEC_DRVINFO | Specify this security driver's functionality.  | X | X  
USEC_AUTHENTICATE | Authenticate the username and password combination.  | X |    
USEC_CLOSE | Release any resources the driver acquired acquired.  | X | X  
USEC_USERPASSINFO | Provide authentication information, such as "Your password will expire in x days".  | X |    
USEC_PASSCHNG | Change the password for a given user.  | X |    
USEC_ENCODE | Encode the contents of InBuf and place the result in OutBuf.  | X |    
USEC_DECODE | Decode the contents of InBuf and place the result in OutBuf.  | X |    
USEC_VERIFY | Indicate whether the specified ESMTP extension is supported. |  | X  
USEC_OPENMSG | Prepare the messages that are to be used in the initialisation and authentication protocol to establish a connection. |  | X  
USEC_CLOSEMSG |  Prepare the messages that are used in the disconnection protocol. |  | X  
USEC_RTINFO | Return runtime information about negotiation options. |  | X  
  
**Subtopics**

  * USEC_AUTHENTICATE  
Authenticate the user name and password combination. 
  * USEC_CLOSE  
Driver is responsible for releasing any resources it acquired.
  * USEC_CLOSEMSG  
Builds the messages that are used in the disconnection protocol
  * USEC_DECODE  
Decode the contents of InBuf and place the result in OutBuf. 
  * USEC_DRVINFO  
Determines the function codes that are valid for this driver.
  * USEC_ENCODE  
Encode the contents of InBuf and place the result in OutBuf.
  * USEC_OPENMSG  
Prepares the messages that are to be sent to the server in order to carry out the initialisation and authentication protocol to establish a connection.
  * USEC_PASSCHNG  
Change the password for a given user. 
  * USEC_RTINFO  
Provide runtime information about the negotiated options of the current or previous connection.
  * USEC_USERPASSINFO  
Provide authentication information
  * USEC_VERIFY  
Indicates whether the specified ESMTP extension is supported.

**Related Information**  

Security Driver Control Structure (USecDrv)

Security Driver Entry Point