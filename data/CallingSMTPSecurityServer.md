[📋 Table of Contents](../toc.md)

---

# Flow of Calls to the SMTP Security Driver API

Calls to an SMTP security driver are issued by operations on the Uniface UPOPMAIL component. These have an equivalent 3GL implementation which handles the actual call.

An instance of the UPOPMAIL component can be used to open a connection and the close it, and then open a connection to another server and close it. The security context is maintained over connections so the driver receives only one call for USEC_DRVINFO. This means that when a connection is closed, the driver should return to exactly the same state it was in after the initial USEC_DRVINFO call. In this way, each new connection is created from the same starting point.

The USEC_RTINFO call provides information about the current or previous connection. When a connection is being made, the driver is marked as _in use_ depending on the USEC_VERIFY call result. Once the driver is _in use_ , it can receive USEC_RTINFO calls. 

API calls are typically issued in the following order:

Table 1. Flow of API Calls to the SMTP Security Driver. 

function may be called a number of times 

[] function called if the implementation supports it 

Calling Operation | API Function Code  
---|---  
_When opening a connection:_  
SetSecurity | USEC_DRVINFO  
LogonSMTP (may be called implicitly by SendMail)  | USEC_VERIFY  
LogonSMTP (may be called implicitly by SendMail)  | USEC_OPENMSG ...  
_During or after a connection:_  
GetSecurity | [USEC_RTINFO]   
_When closing the connection, if USEC_OPENMSG succeeded:_  
LogoffSMTP (may be called implicitly by SendMail)  |  [USEC_CLOSEMSG]   
_When deleting the instance:_  
upopmail_cleanup | USEC_CLOSE  
  
## Interactions Between UPOPMAIL and Security API Functions

The operations of the UPOPMAIL service are called using its 4GL interface. The 3GL implementations of these operations handle all TCP communication and are the callers of the generic API. 

The following tables show the actions and interactions between the UPOPMAIL and security driver API layers during calls to the SetSecurity and LogonSMTP operations. MyModule is an SMTP security driver implementation. It specifies its own functionality and prepares messages. 

Table 2. During the SetSecurity OperationLayer | Call and Actions  
---|---  
UPOPMAIL Service  
4GL UPOPMAIL  | activate UPOPINSTANCE.SetSecurity("SMTP=MyModule", "user=andy;pass=pandy")   
3GL UPOPMAIL  | SetSecurity (3GL implementation)   
| 

  1. Create API structure Initialise structure with function address of MyModule
  2. Initialize structure with "user=andy;pass=pandy"
  3. Initialize structure with USEC_DRVINFO function code 
  4. Set USE flag to Mandatory
  5. Call MyModule with structure parameter 

Security Driver  
3GL MyModule  | USEC_DRVINFO  
| 

  1. Set bit flag to show USEC_OPENMSG is supported 
  2. Return success

Table 3. During the LogonSMTP OperationLayer | Call and Actions  
---|---  
UPOPMAIL Service   
4GL UPOPMAIL  |  activate UPOPINSTANCE.LogonSMTP("server","","")   
3GL UPOPMAIL  | LogonSMTP (3GL implementation up to first call to API)   
| 

  1. Acquire API structure 
  2. Establish TCP connection to "server"
  3. Send EHLO to server 
  4. "server" responds with a list of supported extensions 
  5. Read and buffer all responses 
  6. Initialize structure with buffer 
  7. Initialize structure with USEC_VERIFY function code 
  8. Call MyModule with structure parameter

Security Driver API   
3GL MyModule  | USEC_VERIFY  
| 

  1. Check the extension implemented in MyModule is present in buffer
  2. Return success because it is supported 

The LogonSMTP would continue and make further calls via the Security Driver API to MyModule using the USEC_OPENMSG function code. MyModule returns the message that is to be sent, and LogonSMTP sends it over its TCP connection.