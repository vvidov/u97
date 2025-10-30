[📋 Table of Contents](../toc.md)

---

# URouter set UST

Dynamically change a specific existing UST, or create a new UST, for the Uniface Router currently being monitored. 

This form can be accessed only by privileged users.

The settings correspond to those specified in the [SERVERS] section of the Uniface Routers assignment file, but do not overwrite them. You can revert to the URouters assignment file by choosing URouter ► Reload asn or by restarting the Uniface Router. The settings for maximums take effect immediately.

## Fields

![Note icon](../images/note_icon.gif)Note: The Maximum fields are the only ones that can be changed for an existing UST. A value of -1 means unlimited. A value of -2 (the default) means do not change.

  * UST namename of an existing UST or for a new UST 

  * Maximum servers allowedsee [/max](max.md "Specify the maximum number of instances of a shared Uniface Server that the Uniface Router can start.")

  * Maximum idle time in secondssee [/maxidle](maxidle.md "Specify the maximum idle period for a shared Uniface Server.")

  * Maximum requests allowedsee [/maxreq](maxreq.md "Specify the maximum number of requests a shared Uniface server can execute.")

  * Working directory serversworking directory for servers started under this UST definition; allowed only for new USTs; see [/dir](dir.md "Specify the working directory for a Uniface application.")

  * Command line switchesfor servers started with this UST. 

Observe the following restrictions regarding command line switches:

    * If the UST you enter matches a specific or a default UST definition, you may not use the /dir and /asn switches. Otherwise, these switches and the switches [/dnp](dnp.md "Register a client application or Uniface Server under a symbolic name with a Uniface Router."), [/ex](ex.md "Instruct the Uniface Router to create an exclusive connection from the client to the Uniface Server."), [/shr](shr.md "Specify that the Uniface Router manages the connection between the client and the Uniface Server."), [/su](su.md "Direct the Uniface Router to start the Uniface Server in the environment of the user"), [-nosu](nosu.md "Direct the Uniface Router to start the Uniface Server via the remote shell -rsh."), [/pri](pri.md "Specify the types of messages sent to the message frame or log file."), and [/drv](drv.md "Specify the role of the Uniface Server.") may be used. 

    * You may not use the [/max](max.md "Specify the maximum number of instances of a shared Uniface Server that the Uniface Router can start."), [/maxidle](maxidle.md "Specify the maximum idle period for a shared Uniface Server."), and [/maxreq](maxreq.md "Specify the maximum number of requests a shared Uniface server can execute.") switches. Use the Maximum fields on this form.

    * The [/drv](drv.md "Specify the role of the Uniface Server.") switch determines the role of the server to be started, for example, ORA for an Oracle database server, FIL for a file server, or SC3 for a Uniface Virtual Machine server. For a database server, the database user name and password will be determined by the first client request assigned to the server. 

If the /drv switch is not specified, it defaults to the ANY server. 

**Related Information**  

urouter.asn

[Uniface Router Monitor](UNIFACE_Router_Monitor.md)

[Uniface Router](UNIFACE_Router.md "The Uniface Router is a multi-threaded process \(urouter\) responsible for interprocess communication in Uniface applications. It listens for requests from Uniface client applications and routes them to the appropriate Uniface Server, and it passes messages between various Uniface applications.")