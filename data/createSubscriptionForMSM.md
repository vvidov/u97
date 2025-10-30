[📋 Table of Contents](../toc.md)

---

# Create a Subscription in SQL Server Compact Database

## Before You Begin

.NET Compact Framework v2.0 or higher must be installed on your Mobile device, as well as MS SQL Server Compact.

  1. Put the mobile device in its cradle and make sure ActiveSync (or Windows Mobile Device Center) has successfully connected to it.

The mobile device should have the SQL Server Compact database, or be a device on which a new database is to be created. 

  2. In SQL Server Management Studio, connect to the SQL Server Compact database by going to menu option File ► Connect Object Explorer. 

  3. In the resulting dialog, select the database for which to create a subscription. 

     1. Choose SQL Server Compact Edition as the as Server type.

     2. In the Database file field, select one of:

        * <Browse for more...>connect to an already existing database. The Browse for files dialog appears, showing all local disks and a node for your mobile device.

        * <New database...> to create a new database on your Mobile device. The Create New SQL Server Compact Database' dialog appears. Click on the Browse button to get the Browse for Directory dialog, also showing all local disks and a node for your mobile device.

     3. Expand the mobile device node and browse to the folder where your database resides, or is to be created.

![Note icon](../images/note_icon.gif)Note: This procedure requires .NET Compact Framework v2.0 or higher to be installed on your Mobile device, as well as MS SQL Server Compact. If either is not installed, then a message is displayed. Exit the dialog, install the missing software on the device, and then start with the create-subscription procedure again.) 

     4. If you elected to create a new database, a name will be generated for it that probably does not suite your needs, so you should modify the name now. 

You can also enter a password, if you want the database to be password protected: if you specify one, then you must remember to specify the same password in your $MSM path in your assignment file on the device. 

After completing this dialog, you will see the first dialog again. 

  4. Press the Connect button. 

A new node is displayed to the left in SQL Server Management Studio for your SQL Server Compact database on your Mobile device. It has its own Replication node, with a Subscriptions node.

  5. Right-click the Subscriptions node of your database, and select New Subscriptions... to start the New Subscription Wizard. 

  6. In Publisher field, select <Find SQL Server Publisher>. 

  7. In the resulting dialog, select the SQL Server where you previously created the merge publication and press Connect. 

All publications for all databases on that server will be shown. 

  8. Select the the merge publication you created, and press Next. 

  9. In the next dialog, give this subscription a name.

  10. In the next dialog, provide the URL to the IIS virtual directory you created previously ([Create an IIS Virtual Directory for Merge Replication](createIisVirtualDirectoryForMSM.md)), in the form:

     * IIS_Machinename of the machine where that IIS is running

     * Aliasexact name supplied in the Alias field when running the Configure Web Synchronization Wizard. 

For example: 

  11. Choose whether the subscription will be anonymous or has to use a specific username/password to log in.

It is recommended that you use a specific username/password. In this case, in the resulting dialog, choose the 2nd option, use SQL Server Authentication, with username 'sa' and its password; other combinations can give rise to very cryptic errors during synchronization. 

  12. Review the summary and click Finish.

When the wizard has finished successfully, it will have put a snapshot of the SQL Server database into the MS SQL Server Mobile database on your Mobile device. 

If an error occurs, click on the message for more information. In addition, in the IIS management console, under the virtual directory you created previously, there may be a log file called SQLCESALOG.TXT, that will contain another message. 

Normally such errors have to do with permissions of the snapshot location or incorrect login information. It can help to give user IUSR_<machine-name> full permissions to the snapshot share. 

Also, when using SQL Server 2005, the following error may indicate that it is necessary to install service pack 2 of SQL Server 2005: 
         
         IIS Error 405 HTTP_STATUS_BAD_METHOD: The HTTP verb used is not allowed.
         HRESULT 0x80004005 (28017)