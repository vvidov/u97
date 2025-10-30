[📋 Table of Contents](../toc.md)

---

# Create a Merge Publication

  1. In SQL Server Management Studio, in the tree structure, expand the SQL-Server-systemname ► Replication node of the SQL Server database from which you want to take the snapshot, and right-click on Local Publications. Then choose New Publication. 

A wizard is displayed that allows you to set several properties of the new publication. For most of them you should accept the default that is already selected, unless there is a reason not to. 

  2. If this is the first time you run this wizard, in response to the prompts, indicate whether your database server is its own distributor, and whether to start the SQL Server Agent service automatically or manually. Also specify the location where you want snapshots to be stored. This location must be shared, so that IIS can access it using a UNC path.

If you have run the wizard before, then these questions will not be asked; the answers you provided the first time will be taken.

  3. When asked which Publication Type, select Merge publication.

This is the only type of publication MS SQL Server Compact supports.

  4. When asked for the Subscriber types, you must select at least the checkbox for SQL Server 2005 Mobile, SQL Server Compact 3.1 and higher.

Clear the other options, unless you will be using this new merge publication with those types of SQL Server, as well as MS SQL Server Compact.

  5. In the Articles dialog, expand the Tables node, and select all the tables you want to replicate into the SQL Server Compact database that is to be used on your mobile device. 

  6. A dialog may be shown that lists Issues that exist, and an explanation of these issues. 

One possible issue is that a table does not have a Uniqueidentifier column. This is required for merge replication, so one will be added to the table in SQL Server. For Uniface this is not a problem, because SQL Server generates field values automatically for this column, but this may have implications for other applications. 

  7. Optionally, you can create Filters in the form of SQL SELECT statements. 

Only those rows are replicated that the SELECT statement produces. If you do not create a filter for a table, all its rows will be replicated. 

  8. When prompted, specify whether to create a snapshot of the database using this merge publication right now, or regularly at a scheduled time, or both. You are also asked to provide login information for the snapshot agent service to use when it creates the snapshot. 

  9. Click Finish.

If you selected the option to create a snapshot now, it will proceed to do so. 

## What to Do Next

When a snapshot is being created, the service SQL Server Agent (<database>) must be running. If it is not running, snapshot creation will fail. If this happens:

  1. Start the service, and in SQL Server Management Studio, right-click on the local publication you just created, and select Launch Replication Monitor. The Replication Monitor will start, and show you a line with your new publication. 

  2. Right-click it and select Start Agent. This will now create the snapshot.