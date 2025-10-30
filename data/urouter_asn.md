[📋 Table of Contents](../toc.md)

---

# urouter.asn

Assignment file for the Uniface Router. You can use the urouter.asn file to specify settings, paths to connectors, and Uniface Server environment definitions, such as USTs. 

Type| Value  
---|---  
Default location: | UnifaceInstallDir\common\adm  
  
## File Sections

The assignment file typically contains the following file sections:

  * [[SETTINGS]](_SETTINGS__819ED0243283EABED1F8815D9E7AC9C4.html "The \[SETTINGS\] section contains settings that control your Uniface application, such as application appearance, I/O behavior, application environment settings, testing, compatibility settings, and so forth.")

  * [[SERVERS]](SERVERS_3DEDED63CD603F933F4C909F6D787900.html "The \[SERVERS\] section specifies the server names \(USTs\) of Uniface Servers, and is used only in the Uniface Router assignment file \(urouter.asn\).")

  * [[PRE_START]](PRE_START_796798AF60A2681A8626B4763AA5BFE9.html "The \[PRE_START\] section specifies Uniface Servers that the Uniface Router should automatically start. Each line specifies a server to be started and provides the same information that a client would provide when requesting a server.")

## Assignment Settings

The [SETTINGS] section can include the following assignment settings:

  * [$DEFAULT_NET](DEFAULT_NET.md "Set the default network path for clients, Uniface servers, or Uniface Routers.")

  * [$DEFAULT_TCP_HOST](DEFAULT_TCPHOST.md "Specify the default host identifier for the local host.")

  * [$DNP](DNP.md "Specify the Uniface Router default network path.")

  * [$MAX_CLIENTS](MAXCLIENTS.md "Specify the maximum number of clients that the Uniface Router can accept for a shared Uniface Server.")

  * [$MAX_MONS](MAXMONS.md "Specify the maximum number of Uniface Router Monitors that the Uniface Router can accept.")

  * [$MAX_SERVERS](MAXSERVERS.md "Specify the maximum number of shared Uniface Servers that the Uniface Router can start. This setting is not applicable to exclusive servers.")

  * [$NET_TIMEOUT](NET_TIMEOUT.md "Specify the maximum length of time that one or more specified network activities can continue. Activities that can be timed out include establishing a connection to the Uniface Router. or an idle process.")

## Command Line Switches

UST definitions in the [SERVERS] section can include (but are not limited to) the following command line switches:

  * [/asn](asn.md "Specify the assignment file used by the application.")

  * [/dir](dir.md "Specify the working directory for a Uniface application.")

  * [/ex](ex.md "Instruct the Uniface Router to create an exclusive connection from the client to the Uniface Server.")

  * [/gates](gates.md "Specify a range of ports to be searched for starting an exclusive server over TCP.")

  * [/hostrc](hostrc.md "Specify that the host name should be used for reconnecting to an exclusive Uniface Server.")

  * [/max](max.md "Specify the maximum number of instances of a shared Uniface Server that the Uniface Router can start.")

  * [/maxreq](maxreq.md "Specify the maximum number of requests a shared Uniface server can execute.")

  * [/maxidle](maxidle.md "Specify the maximum idle period for a shared Uniface Server.")

  * [-nosu](nosu.md "Direct the Uniface Router to start the Uniface Server via the remote shell -rsh.")

  * [/pri](pri.md "Specify the types of messages sent to the message frame or log file.")

  * [/shr](shr.md "Specify that the Uniface Router manages the connection between the client and the Uniface Server.")

  * [/su](su.md "Direct the Uniface Router to start the Uniface Server in the environment of the user") (not supported on iSeries)

This example shows a typical urouter.asn file. The [SETTINGS] and [SERVERS] sections demonstrate the following: 

  * USTs (server names) of several Uniface servers, including the default server default, to be used if none is specified by the client. 

  * The /ex switch used with the /gates switch. The UST PAYROLL example specifies that, for an exclusive connection requested by the client to the Uniface Server, the port selected for the connection should be in the range 3800 to 3999 (/gates)

  * Working directories (/dir) 

  * Assignment files (/asn) 

  * Maximum Uniface Application Server instances allowed ($MAXSERVERS and /max) 

  * Maximum Uniface Router Monitor instances allowed ($MAXMONS) 

  * Maximum requests that can be executed (/maxreq). In a development environment only, maxreq should be set to 1. If this is not done, you will always see the old HTS file. 

  * Maximum idle time (/maxidle) 

## Example: Windows

     [SETTINGS]
    $putmess_log_file = urouter.log
    $MAXSERVERS = 500 
    ; number of Uniface Application Servers allowed
    $MAXMONS = 3 
    ; number of Uniface Router Monitors allowed
    
    [SERVERS]
    DEFAULT = userver.exe /maxidle=2h /dir=..\home\guest
    SALES = userver.exe /max=10 /asn=..\usr\local\sales\asv.asn /dir=..\home\kees
    HR = userver.exe /max=50 /maxreq=100 /asn=..\usr\local\hr\asv.asn
    PAYROLL = userver.exe /ex /gates=3800-3999 /asn=..\usr\secure\payrollasv.asn

## Example: Unix, iSeries, OpenVMS

![Note icon](../images/note_icon.gif)Note: For OpenVMS, the file names follow the VMS convention.

     [SETTINGS]
    $putmess_log_file = urouter.log
    $MAXSERVERS = 500 
    ; number of Uniface Application Servers allowed
    $MAXMONS = 3 
    ; number of Uniface Router Monitors allowed
    
    [SERVERS]
    DEFAULT = userver -maxidle=2h -dir=/home/guest
    SALES = userver -max=10 -asn=/usr/local/sales/asv.asn -dir=/home/kees
    HR = userver -max=50 -maxreq=100 -asn=/usr/local/hr/asv.asn
    PAYROLL = userver -ex -gates=3800-3999 -asn=/usr/secure/payrollasv.asn

**Related Information**  

[Uniface Router](UNIFACE_Router.md "The Uniface Router is a multi-threaded process \(urouter\) responsible for interprocess communication in Uniface applications. It listens for requests from Uniface client applications and routes them to the appropriate Uniface Server, and it passes messages between various Uniface applications.")

[Configuring the Uniface Router](Configuring_the_UNIFACE_Router.md "To configure the Uniface Router, you need to edit its assignment file, where you can define the Uniface Servers that the Uniface Router can start, and their configuration parameters.")

[Define Uniface Server Types (USTs)](Define_the_UST_for_a_UNIFACE_Application_Server.md "Each UST identifies a specific Uniface Server configuration. It can be defined in the assignment file of the Uniface Router, or it can be provided to the Uniface Router by a Uniface Server that has been started manually.")