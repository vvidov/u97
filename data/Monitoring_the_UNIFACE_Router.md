[📋 Table of Contents](../toc.md)

---

# Monitoring the Uniface Router

The activities that you can perform with the Uniface Router Monitor depend on whether or not you are a privileged user. You must have privileged user status to use the Uniface Router Monitor to stop and start servers, stop the Uniface Router, and perform other privileged operations.

## Before You Begin

Before starting the Uniface Router Monitor, ensure that the Router Monitors assignment file urmon.asn is located in your installation directorys adm subdirectory.

To use the Uniface Router Monitor:

  1. Start the Uniface Router Monitor. 

Choose Urouter ► Monitor from the Windows Start menu. 

By default, the Connect dialog is displayed, but this behavior can be altered by editing the monitor settings.

  2. Connect the Monitor to the Uniface Router. 

     1. If the Router Monitor is running but not connected, choose URouter ► Connect.

     2. If you are already connected and want to connect to another Uniface Router, choose URouter ► Disconnect, then choose URouter ► Connect.

     3. In the Connect dialog, provide the following information:

Table 1. Uniface Router Monitor Connection FieldsField | Description  
---|---  
Hostname | Identifier of the host on which the Uniface Router is running; for example, localhost or LABHOST-PC0001, or an IP address in TCP4 format, such as 172.12.12.16.  
Network protocol | Network protocol used to connect the Router Monitor to the Uniface Router. The default value is TCP. ![Note icon](../images/note_icon.gif)Note: The Router Monitor must connect to the Uniface Router using TCP4. It has not yet been upgraded to use TCP6 connections, although it will display both TCP4 and TCP6 connections.  
Address / port | Address or port on the host that the Uniface Router is listening to. By default, this is 13001.  
Become privileged user | If selected, the following fields are displayed:
        * Usernameuser name must be the same as the account under which the Uniface Router is running, or UROUTER. It is not hidden, scrambled, nor encoded.
        * PasswordIt is not scrambled nor encoded, but is replaced by *** in the forms where it appears.
![Note icon](../images/note_icon.gif)Note: The user name and password will be authenticated on the machine running the Uniface Router, so they must represent a valid account on that machine.  
  
You can connect a single Monitor to only one Uniface Router at a time. However, it is possible to have multiple Monitors connected to a single Uniface Router. Use the [$MAX_MONS](MAXMONS.md "Specify the maximum number of Uniface Router Monitors that the Uniface Router can accept.") assignment setting in urouter.asn to specify the number of Router Monitors allowed to connect to the Uniface Router.

![Note icon](../images/note_icon.gif)Note: If the Uniface Router is not running, or if it is listening to a different port number, the Router Monitor cannot make a connection. 

  3. Optionally, define and save the connection settings and other preferences. For more information, see Specify Preferences for the Uniface Router Monitor.

Monitor Uniface Router Performance

The Uniface Router Monitor shows the settings and status of the Uniface Router, and Uniface Servers and clients that are using the Router.

By default, the Monitors main form displays the Uniface Routers static properties and dynamic properties. Two other windows display dynamic lists of connected Uniface Servers and clients. A small icon with the text Periodically updating is displayed on the main form to indicate that dynamic information is being shown. 

  4. Show the information you want to view.

     1. To show the Uniface Routers dynamic properties, choose URouter ► Show dynamic.

To display only static properties, choose Hide dynamic

     2. To show the Servers using this Uniface Router, choose Servers ► Show. 

     3. To show the clients, choose Clients ► Show

     4. To display dynamic state information about a Uniface Server or a client, double-click its Detail button (>>).

![Note icon](../images/note_icon.gif)Note: The Router Monitor is listed as a client.

     5. To hide information, choose the Hide option under URouter, Servers, or Clients.

  5. If you want to use the Uniface Router Monitor to start and stop Uniface servers and other tasks, .

For more information, see [Acquire Privileged User Status for the Uniface Router Monitor](Acquire_privileged_user_status.md "If you have privileged user status, you can use the Uniface Router Monitor to stop and start Uniface Servers, change Uniface Router settings, change and add Uniface server type \(UST\) settings, stop the Uniface Router, and reload the Uniface Routers assignment file.").. This enables you to:

     * [Change Uniface Router Settings](Change_UNIFACE_Router_settings.md "If you are a privileged user, you can use the Uniface Router Monitor to dynamically change the settings for the Uniface Router. In addition, you can set the value of the $IOPRINT assignment setting for the Uniface Router and you can specify the message to be sent to clients or Router Monitors when they are unable to connect to the Uniface Router.")

     * [Define USTs Dynamically](Change_UNIFACE_Server_Type.md "If you are a privileged user, you can use the Uniface Router Monitor to dynamically create or change a Uniface Server type \(UST\).")

     * Start Uniface Servers from the Uniface Router Monitor

     * Stop Uniface Servers and Routers from the Uniface Router Monitor

**Subtopics**

  * [Connect the Uniface Router Monitor to the Uniface Router](Connect_the_UNIFACE_Router_Monitor_to_the_UNIFACE_Router.md)  

  * Monitor the Performance of the Uniface Router  

  * Specify Preferences for the Uniface Router Monitor  
To control the behavior of the Uniface Router Monitor, you can edit the monitor settings, or preferences, which are stored in urmon.cnf.
  * [Acquire Privileged User Status for the Uniface Router Monitor](Acquire_privileged_user_status.md)  
If you have privileged user status, you can use the Uniface Router Monitor to stop and start Uniface Servers, change Uniface Router settings, change and add Uniface server type (UST) settings, stop the Uniface Router, and reload the Uniface Routers assignment file.
  * [Change Uniface Router Settings](Change_UNIFACE_Router_settings.md)  
If you are a privileged user, you can use the Uniface Router Monitor to dynamically change the settings for the Uniface Router. In addition, you can set the value of the $IOPRINT assignment setting for the Uniface Router and you can specify the message to be sent to clients or Router Monitors when they are unable to connect to the Uniface Router.
  * [Define USTs Dynamically](Change_UNIFACE_Server_Type.md)  
If you are a privileged user, you can use the Uniface Router Monitor to dynamically create or change a Uniface Server type (UST).
  * Stop Uniface Servers and Routers from the Uniface Router Monitor  
If you are a privileged user, you can stop a Uniface Server from the Router Monitor using its Server ID. You can also stop more than one server by specifying matching criteria for servers or matching criteria for clients that are being served.
  * Start Uniface Servers from the Uniface Router Monitor  
If you are a privileged user, you can start one or more Uniface Servers from the Router Monitor.

**Related Information**  

Uniface Router Monitor

Uniface Router

Client state

Server state