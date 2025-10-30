[📋 Table of Contents](../toc.md)

---

# Start servers

Start one or more Uniface Servers under Uniface Router control. 

This form can be accessed only by privileged users.

## Fields

Table 1. Options for Starting ServersField | Description  
---|---  
Number of servers to start | Number of server instances to start; the default is 1. Be aware that the Uniface Router will not exceed its $MAXSERVERS limit.  
User | User name under which the servers will run. On Microsoft Windows NT, do not specify a domain name in the user parameter; the user name is validated against trusted domain servers.   
Password | Password for this user. The user and password must be a valid combination on the Uniface Routers host machine.   
UST | Uniface Server Type to be used for the started servers If you do not enter a UST, the default UST definition will be used, if one exists.   
Command line switches | Optional switches for the started servers. Observe the following restrictions for the command line switches that you enter:

  * If the switches you enter conflict with the switches specified in the USTs definition in the Uniface Routers assignment file, the values in the assignment file take precedence. 
  * You may not specify the UST using the /ust switch.
  * If the UST you enter matches a specific or a default UST definition, you may not use the [/dir](dir.md "Specify the working directory for a Uniface application.") and [/asn](asn.md "Specify the assignment file used by the application.") switches. Otherwise, these switches and the switches [/dnp](dnp.md "Register a client application or Uniface Server under a symbolic name with a Uniface Router."), [/ex](ex.md "Instruct the Uniface Router to create an exclusive connection from the client to the Uniface Server."), [/shr](shr.md "Specify that the Uniface Router manages the connection between the client and the Uniface Server."), [/su](su.md "Direct the Uniface Router to start the Uniface Server in the environment of the user"), [-nosu](nosu.md "Direct the Uniface Router to start the Uniface Server via the remote shell -rsh."), [/pri](pri.md "Specify the types of messages sent to the message frame or log file.") and [/drv](drv.md "Specify the role of the Uniface Server.") may be used. 
  * You may not use the [/max](max.md "Specify the maximum number of instances of a shared Uniface Server that the Uniface Router can start."), [/maxidle](maxidle.md "Specify the maximum idle period for a shared Uniface Server."), and [/maxreq](maxreq.md "Specify the maximum number of requests a shared Uniface server can execute.") switches.
  * The /drv switch determines the type of server to be started, for example, ORA for an Oracle database server, FIL for a file server, or SC3 for a Uniface Virtual Machine server. If the /drv switch is not specified, it defaults to the ANY server. For a database server, you may not specify the database user name and password; they will be determined by the first client request assigned to the server.