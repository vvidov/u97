[📋 Table of Contents](../toc.md)

---

# Synchronize Database Changes

Once the publication, subscription, and IIS virtual directory is in place, you can take the mobile device out of its cradle, disconnecting from ActiveSync (or Windows Mobile Device Center). 

You can run your Uniface application, adding, deleting and changing records in the tables of the SQL Server snapshot that was placed in the SQL Server Compact database on the device. You will later need to propagate those changes back to the original SQL Server database, and incorporate changes that were made by others in the SQL Server database into your SQL Server Compact database on your device. 

  1. Place the device in its cradle and establish a connection with ActiveSync (or Windows Mobile Device Center).

  2. Start SQL Server Management Studio, and connect it to the SQL Server Compact database on your device (as described in [Create a Subscription in SQL Server Compact Database](createSubscriptionForMSM.md). 

  3. Go to Replication ► Subscriptions, right-click on the subscription you made, and select Synchronise Subscription.

  4. In the subsequent dialog, click OK.

All changes you made on your device will be propagated to the SQL Server database, and all changes made to the SQL Server database will be propagated to your device.

During synchronization, conflicts may occurr. These must be resolved, as described in [Resolve Synchronization Conflicts](resolveSynchronizationConflicts.md).