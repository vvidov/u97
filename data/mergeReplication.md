[📋 Table of Contents](../toc.md)

---

# Merge Replication

## Before You Begin

To use Merge Replication, you must have:

  * IIS (Internet Information Services) installed on your Windows Workstation

  * SQL Server 2005 Compact Edition Server Tools (for 3.0 & 3.1) or SQL Server Compact 3.5 Server Tools (for 3.5). 

It is important that the tool versions match the database productfor MS SQL Server Mobile 3.0 or Compact Edition 3.1, you can use SQL Server Management Studio 2005, Visual Studio 2005 and SQL Server 2005 Compact Edition Server Tools. For MS SQL Server Compact 3.5, you must use only the 2008 versions of those products.

![Caution icon](../images/caution_icon.jpg)Caution:

Using the 2008 versions of these tools with version 3.0 and 3.1 of the database will create incompatible databases, upgrade your 3.0/3.1 database to version 3.5 (thus making it incompatible), or cause very cryptic error messages. 

To take a snapshot from your MS SQL Server database and put it into an MS SQL Server Mobile database on your device, you need to complete the following steps: 

  1. Install additional software (if not already done): 

     1. Install IIS (Internet Information Services) on your Windows workstation.

     2. Install SQL Server Management Studio.

     3. Install SQL Server 2005 Compact Edition Server Tools (for 3.0 & 3.1) or SQL Server Compact 3.5 Server Tools (for 3.5) on your Windows workstation. 

     4. On your Windows Mobile device, install .NET Compact Framework v2.0 or higher.

  2. Create a merge publication in your SQL Server database. For more information, see [Create a Merge Publication](createMergePublication.md).

  3. Use the Configure Web Synchronization Wizard to create an IIS virtual directory. For more information, see [Create an IIS Virtual Directory for Merge Replication](createIisVirtualDirectoryForMSM.md)..

  4. Create a Subscription in SQL Server Compact Database or Mobile Database. For more information, see [Create a Subscription in SQL Server Compact Database](createSubscriptionForMSM.md).

  5. Periodically, synchronize database changes, and resolve any conflict that may occur. For more information, see Synchronize Database Changes and Resolve Synchronization Conflicts.