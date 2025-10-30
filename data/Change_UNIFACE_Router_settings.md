[📋 Table of Contents](../toc.md)

---

# Change Uniface Router Settings

If you are a privileged user, you can use the Uniface Router Monitor to dynamically change the settings for the Uniface Router. In addition, you can set the value of the $IOPRINT assignment setting for the Uniface Router and you can specify the message to be sent to clients or Router Monitors when they are unable to connect to the Uniface Router.

For example, you can limit the number of clients, Uniface Servers, and Router Monitors that can be connected to the Uniface Router.

If you have used the Router Monitor to change the Uniface Router settings or server types (USTs), and you wish to revert to the original settings, you can reload the assignment file. It is also possible to manually edit urouter.asn and then reload it.

  1. To dynamically change the Uniface Routers settings:

     1. Choose URouter ► Change Settings.

     2. Specify settings, as desired.

The settings for maximums correspond to those specified in the [SETTINGS] section of the Uniface Routers assignment file urouter.asn, but do not overwrite them. You can revert to the Uniface Routers assignment file by choosing URouter ► Reload asn or by restarting the Uniface Router.

Table 1. Uniface Router SettingsField | Description  
---|---  
Maximum clients allowed | See [$MAX_CLIENTS](MAXCLIENTS.md "Specify the maximum number of clients that the Uniface Router can accept for a shared Uniface Server.") A value of -1 in this field, and/or in the other Maximum fields, means unlimited.  If you enter a value of -2 in this field, and/or in the other Maximum fields, it means do not change.  
Maximum servers allowed | See [$MAX_SERVERS](MAXSERVERS.md "Specify the maximum number of shared Uniface Servers that the Uniface Router can start. This setting is not applicable to exclusive servers.")  
Maximum monitors allowed | See [$MAX_MONS](MAXMONS.md "Specify the maximum number of Uniface Router Monitors that the Uniface Router can accept.")  
$IOPRINT setting | Specify the value of $IOPRINT for the Uniface Router Use the $IOPRINT assignment setting to send Uniface Router information to the Routers log file,as defined by $PUTMESS_LOG_FILE.  
Message to new clients | Specify a message to be sent to clients and to all other Router Monitors that are refused connection because of exceeding the limit. For example, you might need to disable new clients while maintaining the Uniface Router. When you dynamically change the maximum number of clients allowed to connect to the Uniface Router, you can also supply a message saying Routine maintenance \- Uniface Router will be available in 5 minutes. This message is then displayed to a new client that attempts to connect to the Uniface Router.  
  
     3. Click OK.

The changes to these settings take effect immediately.

  2. To reload the Uniface Routers assignment file, choose URouter ► Reload asn.

Although all values are reset, only those values which pertain to starting and stopping servers have an effect. In particular, changing the [$DEFAULT_NET](DEFAULT_NET.md "Set the default network path for clients, Uniface servers, or Uniface Routers.") setting has no effect.

**Related Information**  

urouter.asn

Uniface Router

Uniface Router Monitor

[Acquire Privileged User Status for the Uniface Router Monitor](Acquire_privileged_user_status.md "If you have privileged user status, you can use the Uniface Router Monitor to stop and start Uniface Servers, change Uniface Router settings, change and add Uniface server type \(UST\) settings, stop the Uniface Router, and reload the Uniface Routers assignment file.")