[📋 Table of Contents](../toc.md)

---

# /stop (and /shut)

Stop a running Uniface Router. 

/stop {="ServiceName"} {tcp:+PortNumber} 

## Description

The /stop switch (synonymous with /shut and equivalent to the DOS command net stop) is used only on the command line with urouter.exe to stop a running Uniface Router. 

ServiceName is the name of a Uniface Router service, installed using the /inst switch. If you do not specify the ServiceName clause, the default name Uniface9 URouter is used.

PortNumber is the number of the port to which the Uniface Router listens. If you do not specify the tcp clause, or a port number, the defaults TCP and port 13001 are used. 

For example: 

  * urouter.exe /stop

  * urouter.exe /stop tcp:+13001

  * urouter.exe /stop="MyRouter" tcp:+13002

The behavior of /stop (and /shut) differs on Microsoft Windows NT and Unix: 

  * On Microsoft Windows NT, /stop stops the Uniface Router service. It is equivalent to specifying the following MS/DOS command: 
        
        net.exe stop "uniface9 urouter"

  * On Unix, /stop is used in conjunction with a new Uniface Router to stop another running Uniface Router. The new Uniface Router sends a stop message over TCP to the running Uniface Router. Both Uniface Routers must be on the same node.