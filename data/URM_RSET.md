[📋 Table of Contents](../toc.md)

---

# URouter Settings

Dynamically change settings for the Uniface Router currently being monitored. The changes to these settings take effect immediately.

This form can be accessed only by privileged users.

The settings for maximums correspond to those specified in the [SETTINGS] section of the Uniface Routers assignment file, but do not overwrite them. You can revert to the Uniface Routers assignment file by choosing URouter ► Reload asn or by restarting the Uniface Router.

## Fields

Table 1. Uniface Router SettingsField | Description  
---|---  
Maximum clients allowed | See [$MAX_CLIENTS](MAXCLIENTS.md "Specify the maximum number of clients that the Uniface Router can accept for a shared Uniface Server.") A value of -1 in this field, and/or in the other Maximum fields, means unlimited.  If you enter a value of -2 in this field, and/or in the other Maximum fields, it means do not change.  
Maximum servers allowed | See [$MAX_SERVERS](MAXSERVERS.md "Specify the maximum number of shared Uniface Servers that the Uniface Router can start. This setting is not applicable to exclusive servers.")  
Maximum monitors allowed | See [$MAX_MONS](MAXMONS.md "Specify the maximum number of Uniface Router Monitors that the Uniface Router can accept.")  
$IOPRINT setting | Specify the value of [$IOPRINT](IOPRINT.md "Specify the types of messages sent to the message frame or log file.") for the Uniface Router Use the $IOPRINT assignment setting to send Uniface Router information to the Routers log file,as defined by [$PUTMESS_LOG_FILE](PUTMESS_LOGFILE.md "Copy the message frame contents to one or more files.").  
Message to new clients | Specify a message to be sent to clients and to all other Router Monitors that are refused connection because of exceeding the limit. For example, you might need to disable new clients while maintaining the Uniface Router. When you dynamically change the maximum number of clients allowed to connect to the Uniface Router, you can also supply a message saying Routine maintenance \- Uniface Router will be available in 5 minutes. This message is then displayed to a new client that attempts to connect to the Uniface Router.  

**Related Information**  

urouter.asn

[Uniface Router](UNIFACE_Router.md "The Uniface Router is a multi-threaded process \(urouter\) responsible for interprocess communication in Uniface applications. It listens for requests from Uniface client applications and routes them to the appropriate Uniface Server, and it passes messages between various Uniface applications.")