[📋 Table of Contents](../toc.md)

---

# /inst

Specify a unique service name by which the Uniface Router should be installed and registered on Microsoft Windows.

/inst {="ServiceName"} {tcp:{HostID}{+PortNumber}}

## Parameters

  * ServiceNameservice name by which the Uniface Router is registered. If you do not specify the ServiceName, the default name Uniface9 URouter is used. 

tcpnetwork protocol

  * HostIDhost identifier for this URouter service. If you do not specify a host identifier, the default is localhost. The format of HostID determines the TCP protocol version to be used. See Host Identification for TCP/IP

  * PortNumberport number on which this URouter service listens. If you do not specify a port, the default port number 13001 is used. 

## Description

![Note icon](../images/note_icon.gif)Note: You can use the /inst switch only on the DOS command line for the Uniface Router (urouter.exe), and only on Microsoft Windows platforms that support services.

Use the /inst switch with urouter.exe to specify a unique service name by which the Uniface Router should be installed and registered. You can register as many Uniface Router services as you need.

Parameters following the /inst switch are not checked for syntax. If there are errors, the Uniface Router is installed successfully. However, you cannot start it and a system error message (-1067) is issued. If this happens, use the /show switch to check the parameters. Then stop, remove, reinstall, and restart the Uniface Router, using /stop (or net stop), /rem, /inst, and net start, respectively.

## Starting Uniface Router Services

To start URouter services, do one of the following:

  * From the DOS command line, enter net start "ServiceName"

  * In the Windows Services control panel, find the installed URouter service in the service list, and click Start. 

If you specify parameters in the Startup Parameters field before you start the installed URouter service, these parameters take precedence over the ones specified at the time of installing the URouter service.

At startup, the Uniface Router initiates a network listen thread for each specified network protocol, up to a maximum of four different networks. You can specify four different network protocols, or the same protocols on different port numbers, or a combination. For example: 

urouter.exe /inst tcp:+13001 tcp:host+13002

If you do not specify a network protocol and port when starting the Uniface Router on the command line, the values are determined using the following sources, in order: 

  1. $DEFAULT_NET assignment in the [SETTINGS] section of the Uniface Router assignment file. For example: 
         
         [SETTINGS]
         $DEFAULT_NET = TCP:+13001

  2. Hardcoded default protocol TCP and default port number 13001.