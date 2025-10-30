[📋 Table of Contents](../toc.md)

---

# Resolve Synchronization Conflicts

During synchronization, conflicts may occur, for example, if a record with the same primary key has been added on both the device and in the SQL Server database. In this case, it is not obvious which of the two records should be taken, so there is a conflict. 

This will result in a cryptic error at the end of the synchronization: 

    [ <table-name>, Insert/Update, {...} ] HRESULT 0x80040E2F (28549) 

All non-conflicting rows will have been synchronized, only the rows that have a conflict are not. 

  1. To view all conflicts that have occurred, connect to the SQL Server database, right-click on the publication, and select View Conflicts.

  2. Double-click on a table to resolve the conflict

This starts the Replication Conflict Viewer, which shows two columns: Conflict winner and Conflict loser, showing the field values of the records. 

  3. To resolve the conflict, you can:

     * Edit the values to resolve the conflict by inserting a different row. 

     * Click the Submit Winner button to take the values from the Conflict winner  column and discard the row displayed in the Conflict loser column

     * Click the Conflict Loser button to take the row displayed under the Conflict loser column and discard the Conflict winner row. If the Conflict winner column does not show the row values but instead an error message, then the conflict can only be resolved by clicking the Conflict winner button; the other button will give you another error message. 

  4. To propagate the resolved rows to the SQL Server Compact database on your Mobile device:

     1. Right-click on the subscription again, and select Synchronize Subscription.

     2. Select the Reinitialize subscription checkbox and choose whether the conflicting rows from the device must be uploaded, overwriting the ones in the SQL Server database (and overriding the conflict resolution done by the Replication Conflict Viewer), or to discard the conflicting rows on the device, replacing them with the rows in SQL Server that the Replication Conflict Viewer has created.

     3. Press OK.

When finished, all conflicts have been resolved; the rows on the device are now identical to the ones in the SQL Server database.