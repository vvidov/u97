[📋 Table of Contents](../toc.md)

---

# Connect / Get privileged

Connect to a Uniface Router and/or become a privileged user.

You can connect a single Router Monitor to only one Uniface Router at a time. However, it is possible to have multiple Monitors connected to a single Uniface Router. Use the [$MAX_MONS](MAXMONS.md "Specify the maximum number of Uniface Router Monitors that the Uniface Router can accept.") assignment setting in urouter.asn to specify the number of Router Monitors allowed to connect to the Uniface Router.

## Fields

Table 1. Uniface Router Monitor Connection FieldsField | Description  
---|---  
Hostname | Identifier of the host on which the Uniface Router is running; for example, localhost or LABHOST-PC0001, or an IP address in TCP4 format, such as 172.12.12.16.  
Network protocol | Network protocol used to connect the Router Monitor to the Uniface Router. The default value is TCP. ![Note icon](../images/note_icon.gif)Note: The Router Monitor must connect to the Uniface Router using TCP4. It has not yet been upgraded to use TCP6 connections, although it will display both TCP4 and TCP6 connections.  
Address / port | Address or port on the host that the Uniface Router is listening to. By default, this is 13001.  
Become privileged user | If selected, the following fields are displayed:

  * Usernameuser name must be the same as the account under which the Uniface Router is running, or UROUTER. It is not hidden, scrambled, nor encoded.
  * PasswordIt is not scrambled nor encoded, but is replaced by *** in the forms where it appears.

![Note icon](../images/note_icon.gif)Note: The user name and password will be authenticated on the machine running the Uniface Router, so they must represent a valid account on that machine.  
  
![Note icon](../images/note_icon.gif)Note: You can specify the default values for these fields by specifying Monitor preferences.

## How to

[Connect the Uniface Router Monitor to the Uniface Router](Connect_the_UNIFACE_Router_Monitor_to_the_UNIFACE_Router.md)

[Specify Preferences for the Uniface Router Monitor](Specify_preferences_for_the_UNIFACE_Router_Monitor.md "To control the behavior of the Uniface Router Monitor, you can edit the monitor settings, or preferences, which are stored in urmon.cnf.")

**Related Information**  

[Uniface Router](UNIFACE_Router.md "The Uniface Router is a multi-threaded process \(urouter\) responsible for interprocess communication in Uniface applications. It listens for requests from Uniface client applications and routes them to the appropriate Uniface Server, and it passes messages between various Uniface applications.")