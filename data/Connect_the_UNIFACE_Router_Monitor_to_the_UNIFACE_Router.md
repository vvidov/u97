[📋 Table of Contents](../toc.md)

---

# Connect the Uniface Router Monitor to the Uniface Router

You can connect a single Router Monitor to only one Uniface Router at a time. However, it is possible to have multiple Monitors connected to a single Uniface Router. Use the [$MAX_MONS](MAXMONS.md "Specify the maximum number of Uniface Router Monitors that the Uniface Router can accept.") assignment setting in urouter.asn to specify the number of Router Monitors allowed to connect to the Uniface Router.

To connect the Uniface Router Monitor to a Uniface Router:

  1. Start the Uniface Router Monitor. 

     * By default, the Connect dialog is displayed, but this behavior can be altered by editing the monitor settings.

     * If the Router Monitor is running but not connected, choose URouter ► Connect

     * If you are already connected and want to connect to another Uniface Router, choose URouter ► Disconnect, then choose URouter ► Connect.

  2. In the Connect dialog, provide the following information:

Table 1. Uniface Router Monitor Connection FieldsField | Description  
---|---  
Hostname | Identifier of the host on which the Uniface Router is running; for example, localhost or LABHOST-PC0001, or an IP address in TCP4 format, such as 172.12.12.16.  
Network protocol | Network protocol used to connect the Router Monitor to the Uniface Router. The default value is TCP. ![Note icon](../images/note_icon.gif)Note: The Router Monitor must connect to the Uniface Router using TCP4. It has not yet been upgraded to use TCP6 connections, although it will display both TCP4 and TCP6 connections.  
Address / port | Address or port on the host that the Uniface Router is listening to. By default, this is 13001.  
Become privileged user | If selected, the following fields are displayed:
     * Usernameuser name must be the same as the account under which the Uniface Router is running, or UROUTER. It is not hidden, scrambled, nor encoded.
     * PasswordIt is not scrambled nor encoded, but is replaced by *** in the forms where it appears.
![Note icon](../images/note_icon.gif)Note: The user name and password will be authenticated on the machine running the Uniface Router, so they must represent a valid account on that machine.  
  
To specify the default values for these fields, see 

If the Uniface Router is not running, or if it is listening to a different port number, the Router Monitor cannot make a connection. 

**Related Information**  

Uniface Router Monitor

Uniface Router