[📋 Table of Contents](../toc.md)

---

# Stop and Start the Uniface Router

There may be occasions when you need to stop and restart the Uniface Router for system administrative purposes. 

## Before You Begin

The Uniface Router (URouter) must be started with high privileges because it normally starts servers running under different user accounts. 

  * On Windows 7 and 8 the URouter normally runs as a Service under the local system account, which provides sufficient privileges. 

  * On most other platforms, including Windows 10 and higher, the user must be an Administrator to start and stop the Uniface Router.

![Note icon](../images/note_icon.gif)Note: Before stopping the Uniface Router, it is recommended that you stop all client applications registered to it. Failure to do so causes these applications to stop responding.

When the Uniface Router is stopped, it automatically stops all shared server processes it started, but it cannot stop the client application or exclusive servers. 

  * To stop and start the URouter service on Windows, you can do one of the following:

    1. Use the Services app. Choose Start and search for Services, select the Uniface URouter service, and choose Start, Stop, or Restart, as appropriate.

    2. Use the native Windows program net.exe. For example: 
           
           net.exe stop "Uniface URouter" 

    3. Use the URouter.exe executable to stop the service with the command. For example:
           
           urouter.exe /stop="Uniface URouter"

On Microsoft Windows, /stop stops the Uniface Router service, which is automatically installed during installation. For more information, see [Installing the Uniface Router as a Service](InstallingURouterAsService.md "On Microsoft Windows, Uniface automatically installs the Uniface Router as a service. You can install additional Uniface Routers as separate services.").

  * To stop the Uniface Router on non-Windows platforms, use the URouter executable:

urouter /stop Protocol:+Listening Port

For example: urouter /stop tcp:+13001 

The /stop switch is used in conjunction with a new Uniface Router to stop another running Uniface Router. The new Uniface Router sends a stop message over TCP to the running Uniface Router. Both Uniface Routers must be on the same node. 

  * To start the Uniface Router on non-Windows platforms, you can use the urouter executable:

urouter {NetworkProtocol:+PortNumber} {NetworkProtocol:+PortNumber} {NetworkProtocol:+PortNumber} {NetworkProtocol:+PortNumber}

For example:

urouter tcp:+13001 tcp:+13002

Uniface provides a script (common/bin/urouter.sh) that uses this command. The script also provides a restart capability in case the URouter unexpectedly fails. It is therefore recommended that you edit this script and use it to start the Uniface Router.

## Example: Starting the Uniface Router with Multiple Listening Threads

The following instruction starts a Uniface Router with three listen threads:

  * On Windows, the Uniface Router is installed as a service:

`urouter.exe /inst="Uniface urouter" tcp:+13001 tcp:+13002 tcp:+13003`

  * On Unix and Linux, it is normally run as a background process: `nohup urouter tcp:+13001 tcp:+13002 tcp:+13003`

  * OpenVMS: `Uniface Router tcp:+13001 tcp:+13002 tcp:+13003`

  * iSeries:
        
        set def device-name:[InstallDir]
        @[.adm]insunis
        urouter tcp:+13001 tcp:+13002 tcp:+13003

![Note icon](../images/note_icon.gif)Note:  If you do not specify a network on the command line, the value of the $DEFAULT_NET assignment setting is used. If $DEFAULT_NET is not defined, the default protocol is TCP and the default port number is 13001 (or the port number that was assigned during installation, if 13001 was not available). 

**Related Information**  

urouter

Uniface Router