[📋 Table of Contents](../toc.md)

---

# Define USTs Dynamically

If you are a privileged user, you can use the Uniface Router Monitor to dynamically create or change a Uniface Server type (UST).

For example, if the Uniface Router Monitor shows that too many client requests are queued up for the same shared Uniface Server, you can dynamically change the UST so more Uniface Server instances per user are allowed.

  1. To dynamically create or change the USTs:

     1. In the Uniface Router Monitor, choose URouter ► Change UST.

The URouter Set UST form is displayed. 

The fields in the form correspond to those specified in the [SERVERS] section of the Uniface Routers assignment file urouter.asn, but do not overwrite them. 

     2. Enter the name of the UST that you want to create or change, and specify the other settings.

![Note icon](../images/note_icon.gif)Note: The Maximum fields are the only ones that can be changed for an existing UST. A value of -1 means unlimited. A value of -2 means do not change.

        * UST namename of an existing UST or for a new UST 

        * Maximum servers allowedsee /max

        * Maximum idle time in secondssee /maxidle

        * Maximum requests allowedsee /maxreq

        * Working directory serversworking directory for servers started under this UST definition; allowed only for new USTs; see /dir

        * Command line switchesfor servers started with this UST. 

Observe the following restrictions regarding command line switches:

          * If the UST you enter matches a specific or a default UST definition, you may not use the /dir and /asn switches. Otherwise, these switches and the switches /dnp, /ex, /shr, /su, -nosu, /pri, and /drv may be used. 

          * You may not use the /max, /maxidle, and /maxreq switches. Use the Maximum fields on this form.

          * The /drv switch determines the role of the server to be started, for example, ORA for an Oracle database server, FIL for a file server, or SC3 for a Uniface Virtual Machine server. For a database server, the database user name and password will be determined by the first client request assigned to the server. 

If the /drv switch is not specified, it defaults to the ANY server. 

     3. Click OK.

The settings for maximums take effect immediately.

  2. To revert to the Uniface Routers assignment file, do one of the following:

     * Choose URouter ► Reload asn

     * Restart the Uniface Router.

**Related Information**  

urouter.asn

Uniface Router

Uniface Router Monitor

Uniface Server

[Acquire Privileged User Status for the Uniface Router Monitor](Acquire_privileged_user_status.md "If you have privileged user status, you can use the Uniface Router Monitor to stop and start Uniface Servers, change Uniface Router settings, change and add Uniface server type \(UST\) settings, stop the Uniface Router, and reload the Uniface Routers assignment file.")

Define Uniface Server Types (USTs)