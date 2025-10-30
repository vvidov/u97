[📋 Table of Contents](../toc.md)

---

# /deb

Specify Uniface Debugger options. 

  * Local debugging:

/deb {=} {StartUpShell | /tst Component }

/deb=ProcessIDOnly for the Uniface Debugger

  * Remote debugging:

/deb=tcp:{HostID}+Port:create

/deb=tcp:HostID+Port:wait

/deb=tcp:HostID+Port:nowait

## Parameters

  * StartUpShellapplication startup shell. Starts the application and the Uniface Debugger; the application halts at the first Proc statement.

  * Componentcomponent to debug in test mode

  * HostIDTCP host identifier. The format of HostID determines the TCP protocol version to be used. For more information, see TCP/IP and IPv6 Connector.

  * Portdedicated free port address on the TCP host.

  * createon the TCP host, creates the socket on the designated port of the host machine. 

If the TCP host is the application being debugged, the application halts at the first Proc statement and waits for the Uniface Debugger to connect and take control. 

If the TCP host is the Debugger, create does nothing until an application connects, then the application is halted and control is passed to the Uniface Debugger. 

  * waitif the TCP client is the application being debugged, halts the application at the first Proc statement and waits for the Debugger to become available, then control is passed to the Uniface Debugger. 

If the TCP client is the Uniface Debugger, wait has no special meaning; the Debugger will wait for the application to become available, then you can halt the application by choosing Debug ► Halt in the Debugger. 

  * nowaitif the TCP client is the application being debugged, nowait enables the application for debugging, but does not halt the application if the Uniface Debugger is not available yet. Once the Debugger becomes available, the application halts at the current Proc statement and control is passed to the Uniface Debugger. 

If the TCP client is the Uniface Debugger, nowait has no special meaning; the Debugger will wait for the application to become available, then you can halt the application by choosing Debug ► Halt in the Debugger. 

## Use With

Use /deb on the command line of any Uniface application, including the Uniface Development Environment, to run the application and debug it using the Uniface Debugger.

## Remote Debugging Over TCP/IP

You can debug any Uniface application (both client and server) with a remote Uniface Debugger, where the Debugger runs on one machine and the application on another, communicating with each other over TCP. 

In a remote debugging session using TCP, one of the processes (which can be either the Uniface Debugger or the application being debugged) acts as the TCP host and the other process acts as the TCP client. For example, the Server Debugger runs the Debugger as the TCP host and a Uniface Web Application Server called debug as the client.

  * On one process, designated the TCP host, create a listen port to which the other process machine will connect:

/deb=tcp:+Port:create

On platforms that support TCP IPv6, you can also specify the host identifier in addition to the port:

/deb=tcp:HostID+Port:create

  * On the other process machine, designated the TCP client, specify: 

/deb=tcp:HostID+Port:wait or /deb=tcp:HostID+Port:nowait

![Note icon](../images/note_icon.gif)Note: It is also possible to specify these settings in the Debugger's assignment file to determine the choice of TCP protocol.

Starting an application enabled for TCP debugging has an impact on performance, because it needs to poll for the Debugger to become available.

Use only one TCP port per debugging session; the Uniface Debugger can debug only one process at a time. 

It is not possible to remotely connect to an application that is already running, because of the security risks.

![Caution icon](../images/caution_icon.jpg)Caution:

Although it is easy to configure a Uniface Server process as a debug TCP host (via its UST definition in the Uniface Router assignment file), doing so causes all Uniface Server processes started by the Uniface Router to try to create a port for debugging purposes. Only one will succeed and it is difficult to predict which one that will be. 

## Protecting Proc Code from Being Debugged

If the /nodebug command line switch is used when you start the Uniface Development Environment to compile an application's startup shell and components, they cannot be debugged until they are recompiled with debugging enabled, that is, without the /nodebug command line switch.

The following example runs a Uniface application, starts the Uniface Debugger, and halts the application at the first Proc statement in the Application Execute Trigger in the startup shell:

uniface.exe /asn=my.asn /deb myStartupShell.aps

The following example runs a component (form, service, or report) in test mode, starts the Uniface Debugger, and halts the component at the first Proc statement:

idf.exe /asn=my.asn /deb /tst myComponent

The following example starts the Uniface Debugger and connects to a Uniface application with ProcessID 1234:

udbg.exe /deb=1234

The following example runs a Uniface application on Windows, halts the application at the first Proc statement in the Application Execute Trigger in the startup shell, and waits for a remote Uniface Debugger:

uniface.exe /asn=my.asn /deb=tcp:localhost+13010:create myStartupShell.aps

The following example starts the Uniface Debugger and connects to a remote Uniface application on remotehost:

udbg.exe /deb=tcp:remotehost+13010:wait

**Related Information**  

[Remote Debugging over TCP](Debugging_an_application_remotely_using_the_Debugger.md "You can debug any Uniface application \(both client and server\) with a remote Uniface Debugger, where the Debugger runs on one machine and the application on another, communicating with each other over TCP.")

[Debugging a Web Application Over TCP](DebuggingWebApplicationOverTCP.md "You can debug a web application over TCP either remotely or locally. To do so, you need to start both the Uniface Server and the Uniface Debugger with the /deb command line switch specifying a common port number for the Uniface Debugger.")