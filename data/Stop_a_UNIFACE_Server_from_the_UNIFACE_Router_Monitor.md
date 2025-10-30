[📋 Table of Contents](../toc.md)

---

# Stop Uniface Servers and Routers from the Uniface Router Monitor

If you are a privileged user, you can stop a Uniface Server from the Router Monitor using its Server ID. You can also stop more than one server by specifying matching criteria for servers or matching criteria for clients that are being served.

![Note icon](../images/note_icon.gif)Note: When a Uniface Server connects to the Uniface Router, it is assigned a unique number. This number is the Server ID displayed in the Servers List.

  1. To stop servers:

     1. Select Servers ► Stop. The Stop servers form is displayed.

     2. Specify the stop mode and identify the servers to be stopped.

Table 1. Stop Server OptionsField | Description  
---|---  
Stop mode | Forcedservers are stopped immediately and clients are disconnected. The Uniface Server is stopped irrespective of its state. The stop message is sent to the Uniface Server, and subsequent client messages are not forwarded. Normalexisting clients are allowed to deliver requests to servers until the server reports it has no state, that is, it has no locks and no context (active component instances). At that moment, the server is stopped.   
Stop server with specific ID | ID of the server to stop. When a Uniface Server connects to the Uniface Router, it is assigned a unique ID number which you can see in the Servers list form.   
Stop servers matching profile | Stop servers serving clients matching profile. Enter some or all of the following matching criteria for servers or clients (the field contents are case-sensitive):
        * Hosthost name of the machine on which the servers or clients are running.
        * Useruser name under which the servers or clients are running.
        * USTUniface Server Type (UST) of the servers or clients.
The criteria you enter must be whole words; you cannot use Uniface-style profiles, such as `*` or `?`.  
Stop servers serving clients matching profile  
  
     3. Click OK.

  2. To stop the Uniface Router:

     1. Choose URouter ► Stop URouter. The Stop URouter form is displayed.

     2. Specify the stop mode and enter the message displayed to new clients and monitors that are refused connections.

     3. Click OK.

**Related Information**  

Uniface Router

Uniface Router Monitor

Uniface Server

[Acquire Privileged User Status for the Uniface Router Monitor](Acquire_privileged_user_status.md "If you have privileged user status, you can use the Uniface Router Monitor to stop and start Uniface Servers, change Uniface Router settings, change and add Uniface server type \(UST\) settings, stop the Uniface Router, and reload the Uniface Routers assignment file.")