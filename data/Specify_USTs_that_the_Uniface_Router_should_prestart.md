[📋 Table of Contents](../toc.md)

---

# Pre-Start Uniface Servers 

It is possible for the Uniface Router to automatically start Uniface Servers when the Uniface Router itself starts.

This can be useful when: 

  * The server to be started is effectively a service that should always be available and that has no direct client connection

  * You want to have a server already available for a client the moment the client connects to the server

Pre-starting servers ensures that they are available directly after rebooting the machine.

![Note icon](../images/note_icon.gif)Note: Pre-starting a server is a one-time action. The Uniface Router does not restart them if they unexpectedly exit. Such servers can be re-started by using the Uniface Router Monitor.

The Uniface Router requires the username and password when starting a server. This information is normally supplied by the client request and is defined in the path in the client assignment file.

To configure the Uniface Router to automatically start Uniface Servers:

  1. Update urouter.asn. 

     1. Add or edit the [PRE_START] section.

It contains path definitions similar to those used in a client assignment file to specify an ANY server.

     2. Enter the servers to be started, one per line, and each line unique.

Observe the following:

     * Each line must specify the UST of a single server as given in the [SERVERS] section, because each line causes the Uniface Router to pre-start a single server, for example:
           
           [PRE_START]
           tcp:host|user1|pass1|ust1
           tcp:host|user2|pass2|ust1
           tcp:host|user2|pass2|ust2
           
           [SERVERS]
           ust1 = userver /asn=asn1.asn /dir=d:\dir1
           ust2 = userver /asn=asn2.asn /dir=d:\dir2 

           ;iSeries
           [PRE_START]
           tcp:host|user1|pass1|ust1
           tcp:host|user2|pass2|ust1
           tcp:host|user2|pass2|ust2
           
           [SERVERS]
           ust1 = userver /asn=asn1.asn /dir=IFS:dir1
           ust2 = userver /asn=asn2.asn /dir=IFS:dir1

     * To pre-start two identical servers on the same machine, while still adhering to the uniqueness rule, specify unique host names on two lines, for example:
           
           [PRE_START]
           tcp:host1|user1|pass1|ust1
           tcp:host2|user1|pass1|ust1

     * The host field is optional and may be left empty, but the pipe symbol is required, for example: tcp:|user1|pass1|ust1. The host name field is not actually used, because the Uniface Router determines this information from its own administration. 

     * Servers are started in the order they are specified in the [PRE_START] section, without exceeding the $MAXSERVERS or /max limit specified for the UST.

     * The protocol, user, password, and UST parameters are mandatory.

     * The /ex switch can be specified in the [PRE_START] line after the UST, or in the UST definition in the [SERVERS] section.

Under Unix and iSeries, an exclusive server will open its own listening port, as with the /gates switch.

     * All other switches  (except the /su (or /nosu) switches on iSeries) are supported and may be specified only in the UST definition in the [SERVERS] section

     * Only ANY servers are supported for pre-start

     * There is no provision for scrambling the username and password in the Uniface Router assignment file.

  2. Stop and restart the Uniface Router. For more information, see Stop and Start the Uniface Router.

For the example given above, the Uniface Router will start three servers, one for each of the three lines in the [PRE_START] section. Two of these are started using the [SERVERS] section ust1 definition for user1 and user2, and the third server using the ust2 definition for user2.

**Related Information**  

[[PRE_START]](PRE_START_796798AF60A2681A8626B4763AA5BFE9.html "The \[PRE_START\] section specifies Uniface Servers that the Uniface Router should automatically start. Each line specifies a server to be started and provides the same information that a client would provide when requesting a server.")

[/ex](ex.md "Instruct the Uniface Router to create an exclusive connection from the client to the Uniface Server.")

[/gates](gates.md "Specify a range of ports to be searched for starting an exclusive server over TCP.")

/su

[-nosu](nosu.md "Direct the Uniface Router to start the Uniface Server via the remote shell -rsh.")