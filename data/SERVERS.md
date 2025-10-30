[📋 Table of Contents](../toc.md)

---

# [SERVERS]

The [SERVERS] section specifies the server names (USTs) of Uniface Servers, and is used only in the Uniface Router assignment file (urouter.asn).

UST {=} Executable {/CommandLineSwitch1 /CommandLineSwitchn} {ApplicationShell}

## Arguments

  * USTname of the server. The name of the default or fallback UST is DEFAULT. 

  * ExecutableUniface Server executable, (for example, userver). including the path.

  * CommandLineSwitchcommand line switch and its value, for configuring the Uniface Server (UServer).

On iSeries, each command line switch must be enclosed within single quotes.

  * ApplicationShellname of the startup shell (by default, userver.aps). 

## Switches

The standard command line switches include (but are not limited to): 

  * /asnFor more information, see [/asn](asn.md "Specify the assignment file used by the application.").

  * /dirFor more information, see [/dir](dir.md "Specify the working directory for a Uniface application.").

  * /dnpFor more information, see [/dnp](dnp.md "Register a client application or Uniface Server under a symbolic name with a Uniface Router.").

  * /exFor more information, see [/ex](ex.md "Instruct the Uniface Router to create an exclusive connection from the client to the Uniface Server.").

  * /gatesFor more information, see [/gates](gates.md "Specify a range of ports to be searched for starting an exclusive server over TCP.").

  * /priFor more information, see [/pri](pri.md "Specify the types of messages sent to the message frame or log file.").

  * /shrFor more information, see /shr.

  * /suFor more information, see /su.

  * -nosu (Unix only)For more information, see [-nosu](nosu.md "Direct the Uniface Router to start the Uniface Server via the remote shell -rsh.").

The following switches are only applicable for shared Uniface Servers:

  * /maxFor more information, see [/max](max.md "Specify the maximum number of instances of a shared Uniface Server that the Uniface Router can start.").

  * /maxreqFor more information, see [/maxreq](maxreq.md "Specify the maximum number of requests a shared Uniface server can execute.").

  * /maxidleFor more information, see [/maxidle](maxidle.md "Specify the maximum idle period for a shared Uniface Server.").

![Note icon](../images/note_icon.gif)Note: 

Although you are allowed to use the /ex switch in the Uniface Routers assignment file, it is recommended that you use the /ex switch only in the clients assignment file.

## Description

Each UST defined in the Uniface Router assignment file serves as a command line string to start a userver process. This may result in a command line that exceeds the allowable command line length for your operating system, especially if the /dir and /dnp switches are used. You should therefore ensure that the length of the UST command line conforms to the limits for your platform. 

On Linux and Unix platforms, if the UST command line is too long, it may not be reported to the Uniface Router. In this case, the urouter.log file may report that the Uniface Server was successfully started, but then fails to register and reports a timed-out error. The cause may be a UST command line that is too long, or an error in the assignment file. 

![Tip icon](../images/tip_icon.jpg)Tip: In this case, try starting the Uniface Server manually, using the same command line as specified in the UST definition and adding the /dnp and /drv qualifiers. This can sometimes produce a message from the shell that helps solve the problem.

The following example assignment file shows a [SERVERS] section on Microsoft Windows:

     [SERVERS]
    DEFAULT = c:\uniface\bin\userver.exe /maxidle=2h /dir=..\project
    SALES = c:\uniface\bin\userver.exe /asn=asv.asn /dir=..\home\kees /max=10 myaps.aps
    HR = c:\uniface\bin\userver.exe /asn=asv.asn /max=50 /maxreq=100
    PAYROLL = c:\uniface\bin\userver.exe /asn=usysadm:payrollasv.asn

The following example assignment file shows the same settings on Unix:

     [SERVERS]
    DEFAULT = /userver -maxidle=2h -dir=../project
    SALES = /userver -asn=asv.asn -dir=../home/kees -max=10 myaps.aps
    HR = /userver -asn=asv.asn -max=50 -maxreq=100
    PAYROLL = /userver -asn=usysadm:payrollasv.asn

**Related Information**  

Uniface Server Types (UST)

Uniface Router

userver