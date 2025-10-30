[📋 Table of Contents](../toc.md)

---

# Debugging a Web Application Over TCP

You can debug a web application over TCP either remotely or locally. To do so, you need to start both the Uniface Server and the Uniface Debugger with the /deb command line switch specifying a common port number for the Uniface Debugger. 

In a remote debugging session using TCP, one of the processes (which can be either the Uniface Debugger or the application being debugged) acts as the TCP host and the other process acts as the TCP client. 

The default Uniface installation on Windows provides a pre-configured remote debugging facility for web applications.

You can use this configuration as a model for your own remote debugging environment. Alternatively, you can configure a remote debugging environment in which the Debugger is run as a TCP client, and the Uniface web server as a TCP host.

  1. To debug a web application using the default remote debugging environment:

     1. From the Uniface program group, choose Server Debugger. 

     2. Start the application using the URL 

If the Uniface Tomcat web server is running on a port other than 8080, specify its port number.

  2. To debug a web application using your own remote debugging environment (with Debugger as TCP client, and wasv as host):

     1. On the server machine, modify the urouter.asn file to start the Uniface Server with the /deb command line switch, including the following arguments:

/deb=tcp:+Port:create

Port is the port number on which the Uniface Server listens to the Debugger. For example:

wasv=userver.exe -asn=my.asn -deb=tcp:localhost+13010:create

On platforms that support TCP IPv6, you can specify the host identifier in addition to the port, for example:

/deb=tcp:HostID+Port:create

The format of HostID determines the TCP protocol version to be used. For more information, see TCP/IP and IPv6 Connector..

     2. Restart the Uniface Router.

     3. On the machine where the Uniface Debugger runs, make a shortcut for the Uniface Debugger with the /deb command line switch, including the following arguments:

/deb=tcp:HostID+Port:wait

HostID is the server host identifier (including the domain name if necessary) defined in step 1, and Port is the port number defined in step 1. For example:

\UnifaceInstallDir\bin\udbg.exe /deb=tcp:localhost+13010:wait

     4. Start the Uniface Debugger.

     5. Start your web application.

The Uniface Debugger is now connected to the server process over the TCP connection. 

Closing the Uniface Debugger does not close the remote Uniface Server process. If the remote application is halted, it will be in an endless idle state.

Once the connection is broken between the Uniface Debugger and the remote Uniface Server, it can be reestablished as long as the Uniface Server is running.

It makes no difference whether the remote Uniface Server process is started first, or the Uniface Debugger.

**Related Information**  

/deb