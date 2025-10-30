[📋 Table of Contents](../toc.md)

---

# /gates

Specify a range of ports to be searched for starting an exclusive server over TCP.

/gates=PortFrom-PortTo

## Description

Use the /gates switch in a UST declaration to specify a range of ports to be searched by the Uniface Router when it attempts to start an exclusive server using /ex. For example, on a mobile device that periodically goes out of range of the server, you should use /gates to ensure that it can re-establish the connection when an exclusive connection is required. 

PortFrom and PortTo are decimal port numbers, and PortFrom must be less than PortTo, but no other checks are performed. If specification errors occur, they are reported in the Uniface Routers log file, and no connection is made. If a port cannot be found in the specified range, an error is reported to the client.

The /gates switch can only be used: 

  * For an exclusive connection to a server (started using the /ex command line switch). In effect, /gates turns of connection inheritance. 

  * Over TCP

  * In the [SERVERS] section of the Uniface Routers assignment file 

  * With a UST declaration

For example:

     [SERVERS]
    ; optional default server
    default = userver /dir=/home/xxx
    sales   = userver /ex /gates=3800-4010 /hostrc
    local   = userver /maxidle=600

![Note icon](../images/note_icon.gif)Note: For important information about firewall usage, see [/ex](ex.md "Instruct the Uniface Router to create an exclusive connection from the client to the Uniface Server.").

**Related Information**  

/hostrc