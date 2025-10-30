[📋 Table of Contents](../toc.md)

---

# /hostrc

Specify that the host name should be used for reconnecting to an exclusive Uniface Server.

/hostrc

## Used With

[/ex](ex.md "Instruct the Uniface Router to create an exclusive connection from the client to the Uniface Server.")

## Description

Use the /hostrc switch with a UST declaration in the Uniface Routers assignment file to specify that the host name, rather than the IP address, should be used by the client to reconnect to an exclusive server over TCP. 

This switch is for use with a NAT (Network Address Translation) firewall where the untranslated IP address of the Uniface Server is of no use to the client, so the host name must be used.

The /hostrc switch can be used: 

  * Only for an exclusive connection to a server (see the /ex command line switch)

  * Only over TCP

  * Only in the [SERVERS] section of the Uniface Routers assignment file

  * Only with a UST declaration

For example:

    [SERVERS]
    sales = userver.exe /ex /hostrc

![Note icon](../images/note_icon.gif)Note: On Unix, the /hostrc switch has no effect unless the /gates switch is also specified.

**Related Information**  

[/ex](ex.md "Instruct the Uniface Router to create an exclusive connection from the client to the Uniface Server.")

[/gates](gates.md "Specify a range of ports to be searched for starting an exclusive server over TCP.")