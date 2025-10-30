[📋 Table of Contents](../toc.md)

---

# Monitor Settings

Specify your preferences for the Uniface Router Monitor. 

## Preferences

Table 1. Uniface Router Monitor Settings Preference |  Description |  Initial Default  
---|---|---  
Time between updates |  Frequency at which the Uniface Router is to be polled for dynamic information about the Clients list, the Servers list, and about the current state of the Uniface Router.  ![Note icon](../images/note_icon.gif)Note: The Uniface Router performance might deteriorate if it is polled too frequently. Updates can overlap if large quantities of data are updated or if calls are slow. You should experiment within your environment to find the best polling rate. |  30 seconds  
Connect at startup |  Connect the Router Monitor to the Uniface Router at startup. Supply the default values for Hostname, Network protocol, and Address/port. You can enter some or all values.  ![Note icon](../images/note_icon.gif)Note: The Router Monitor must connect to the Uniface Router using TCP4. It has not yet been upgraded to use TCP6 connections, although it will display both TCP4 and TCP6 connections. ![Tip icon](../images/tip_icon.jpg)Tip:  If you select Store Settings In File URMON.CNF, you can subsequently start the Router Monitor from the command line, or by using a short-cut, without reentering connection information every time. |  On  
|  Become privileged userdisplay the Get privileged dialog when the Router Monitor starts. You can enter the default User name to be used. By default, the check box is cleared. |  Off  
|  Show dynamic information of URouterpoll the Uniface Router periodically for its dynamic state information for display on the main form. By default, the check box is selected. |  On  
Show list of servers |  Display the list of servers according to the specified selection criteria. By default, the check box is selected.

  * All serversdisplay all servers connected to the current Uniface Router on all host machines.
  * Specific serversdisplay those servers with the specified Host, User, and/or UST. You can specify some or all values.
  * Servers serving specific clientsdisplay those servers that are serving clients with the specified Host name, User name, and/or UST. You can specify some or all values.

|  On  
Show list of clients |  Display the dynamic Clients list according to the specified selection criteria. By default, the check box is selected.

  * All clientsdisplay all clients connected to the current Uniface Router on all host machines.
  * Specific clientsdisplay those clients with the specified Host, User, and/or UST. You can specify some or all values.
  * Clients served by specific serversdisplay those clients that are being served by servers with the specified Host name, User name, and/or UST. You can specify some or all values.

|  On  
Store settings in file URMON.CNF |  Store the settings in the Router Monitors configuration file.  ![Note icon](../images/note_icon.gif)Note: Do not modify urmon.cnf. If you want to monitor several Uniface Routers using different Monitor parameters, create multiple configuration files with different names, each of which you can rename to urmon.cnf just before you run the Router Monitor. The default file name is urmon.cnf, but you can change this to a file name and location of your choice in the Router Monitors assignment file urmon.asn, for example: `[FILES] ` `urmon.cnf usysadm:mymon.cnf` |  On  

**Related Information**  

[Uniface Router Monitor](UNIFACE_Router_Monitor.md)

[Uniface Router](UNIFACE_Router.md "The Uniface Router is a multi-threaded process \(urouter\) responsible for interprocess communication in Uniface applications. It listens for requests from Uniface client applications and routes them to the appropriate Uniface Server, and it passes messages between various Uniface applications.")