[📋 Table of Contents](../toc.md)

---

# Acquire Privileged User Status for the Uniface Router Monitor

If you have privileged user status, you can use the Uniface Router Monitor to stop and start Uniface Servers, change Uniface Router settings, change and add Uniface server type (UST) settings, stop the Uniface Router, and reload the Uniface Routers assignment file.

  1. Start the Router Monitor and connect it to the Uniface Router.

For more information, see Connect the Uniface Router Monitor to the Uniface Router.

  2. On the Router Monitors main form, choose URouter ► Authorize to display the Get privileged dialog box.

Enter the user name and password for the account used by the Uniface Router.

  3. If you do not have access to this user name and password, you can do one of the following:

     * Define a user with name urouter. On Microsoft Windows, assign user urouter to the group Uniface Server Users. (This group is created by the Uniface Installer on Microsoft Windows and already has authority for Log on as a batch job.)

     * Start the Uniface Router service as the current user. To do so:

       1. Stop the Uniface Router service. 

       2. Go to the Services dialog, which is available in various ways depending on your Windows version. For example, In File Explorer, right-click Computer and choose Manage.Navigate to the Services item under Services and Applications. 

       3. Click This account and enter the user and password, then grant this user the Log on as a batch job right. 

To start or stop servers from the Router Monitor, you also need to grant the current user the following rights:

          * Act as part of the Operating System

          * Create a token object

          * Log on as a batch job

          * Log on as a service

          * Replace a process level token

To grant these rights on Windows, open the Control Panel and choose Administrative Tools ► Local Security Policy. Choose Local Policies, User Rights Assignment, and add the rights.

       4. Restart the Uniface Router service.

  4. To have privileged user status by default:

     1. In the Uniface Router Monitor, choose File ► Settings

     2. Supply a default user name, but not a default password. 

The password you supply when you acquire privileged user status remains hidden and is not stored.

  5. To cancel privileged user status, choose URouter ► Unauthorize.

**Related Information**  

Uniface Router

Uniface Router Monitor

Authorizing Users on Microsoft Windows Platforms