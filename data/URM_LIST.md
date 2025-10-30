[📋 Table of Contents](../toc.md)

---

# Clients or Servers

Displays a list of clients or a list of servers connected to the Uniface Router. An opened-folder icon at the beginning of a line in the list means that there is an open Client state form or Server state form. Use the Monitor settings form (see Information about clients or Information about servers) to control which clients or servers are displayed 

You can sort the displayed lists by clicking the column headers and you can also adjust the widths of the columns.

## Fields of the client list

  * HostThe host name and IP address of the client

  * ProcessThe process ID of the client

  * TypeThe UST (Uniface Server Type) to which the client is connected. 

If the client is a Web client, its Type is wrd and the clients process ID is a negative number.

Note that the Router Monitor is also a client and is listed with a Type within parentheses (). Its Type is one of the following:

    * MY MONMeans this Router Monitor

    * MONMeans some other Router Monitor

    * PRIVAs a suffix, means the Router Monitor has privileged status

  * UserThe user name of the client

  * NetworkThe connection network to the Uniface Router for this client, for example TCP

  * AddressThe connection address on the Uniface Router, for example, for TCP, the port number

  * ServerThe server for this client

The server can be a DB Connector (displayed with user name and *** for password); or TCP (displayed with host, port, domain, user name, *** for password, and UST); if used, /ex and/or /su are also displayed

  * ConnectedThe date and time that connection occurred

## Fields of the server list

  * Server IdA unique sequential number to identify the server.

When a Uniface Server connects to the Uniface Router, it is assigned a unique number. 

  * ProcessThe process ID of the server

  * TypeThe UST (Uniface Server Type) of the server

  * UserThe user name of the server

  * HostThe host name and IP address of the server

  * StartedThe date and time this server was started

  * NetworkThe connection network to the Uniface Router for this server, for example TCP

  * AddressThe connection address on the Uniface Router, for example, for TCP, the port number

  * Servercan be a DB Connector (displayed with user name and *** for password); or TCP (displayed with host, port, domain, user name, *** for password); or ANY; if used, /ex, /shr, /su, or -nosu are also displayed

  * Max serversMaximum servers for this UST (see /max)

  * Max idleMaximum idle time, in seconds, for this UST (see /maxidle)

  * Max requestsMaximum number of requests allowed for this UST (see /maxreq)

**Related Information**  

[/max](max.md "Specify the maximum number of instances of a shared Uniface Server that the Uniface Router can start.")

[/maxidle](maxidle.md "Specify the maximum idle period for a shared Uniface Server.")

[/maxreq](maxreq.md "Specify the maximum number of requests a shared Uniface server can execute.")

[Uniface Router](UNIFACE_Router.md "The Uniface Router is a multi-threaded process \(urouter\) responsible for interprocess communication in Uniface applications. It listens for requests from Uniface client applications and routes them to the appropriate Uniface Server, and it passes messages between various Uniface applications.")