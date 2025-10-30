[📋 Table of Contents](../toc.md)

---

# Remote Debugging over TCP

You can debug any Uniface application (both client and server) with a remote Uniface Debugger, where the Debugger runs on one machine and the application on another, communicating with each other over TCP. 

In a remote debugging session using TCP, one of the processes (which can be either the Uniface Debugger or the application being debugged) acts as the TCP host and the other process acts as the TCP client. 

In the Uniface program group, Server Debug starts the Uniface Debugger as a TCP host. 

  1. To debug your application using the default remote debugging configuration:

     1. From the Uniface program group, choose Server Debugger. 

     2. Start your own application with the following command line switch:

/deb=localhost+13002:wait

If the Server Debug shortcut specifies a different port number, use that instead of 13002.

  2. Alternatively, you can set up and use your own debugging environment.

![Note icon](../images/note_icon.gif)Note: The following instructions specify the application as the host and the Debugger as the client. It makes no difference whether the remote application is started first, or the Uniface Debugger.

     1. On one machine, designated the TCP host, start the Uniface application using the /deb command line switch, including the following arguments:

/deb=tcp:+Port:create

Port is the port number on which the Uniface application listens for the Uniface Debugger to connect to.

On platforms that support TCP IPv6, you can also specify the host identifier in addition to the port, for example:

/deb=tcp:HostID+Port:create

The format of HostID determines the TCP protocol version to be used. For more information, see TCP/IP and IPv6 Connector.

For example:

        * On Unix: $uniface -asn=my.asn -deb=tcp:serverhost+13010:create my.aps

        * On Windows: uniface.exe /asn=my.asn /deb=tcp:serverhost+13010:create my.aps

The application starts and halts at the first Proc statement. It is possible that the application will not yet be visible on your screen.

![Note icon](../images/note_icon.gif)Note: Starting an application enabled for TCP debugging has an impact on performance, because it needs to poll for the Debugger to become available.

     2. On another machine, start the Uniface Debugger with the /deb command line switch, including the following arguments:

/deb=tcp:HostID+Port:wait

        * HostIDhost identifier of the machine the Uniface application is running on

        * Portport number on which the application is listening for the Uniface Debugger. For example:

For example: udbg.exe /deb=tcp:serverhost+13010:wait

The Uniface Debugger starts, connects to the remote Uniface application, and displays the halted application's first Proc statement.

The Uniface Debugger is now connected to the remote application over a TCP connection.

## What to Do Next

Closing the Uniface Debugger will not close the remote application. If the remote application is halted, it will be in an endless idle state.

Once the connection is broken between the Uniface Debugger and the remote application, it cannot be re-established without restarting both the application and the Uniface Debugger.

**Related Information**  

/deb