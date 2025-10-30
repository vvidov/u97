[📋 Table of Contents](../toc.md)

---

# MS SQL Server Mobile/Compact Installation

A version of MS SQL Server Compact is pre-installed on Windows Mobile 6 devices, but must be manually installed on Windows Mobile 5.

On devices that have Windows Mobile 6, MS SQL Server Compact 3.1 is pre-installed as part of the Operating System; you do not have to install anything if you are happy with that version. If your device runs Windows Mobile 5, you will need to install it yourselves. 

If you have an existing database .sdf file that you want to access with Uniface, you must install the corresponding version of MS SQL Server Mobile/Compact. A database created with version 3.0 or 3.1 is not compatible with version 3.5, and vice versa, although you can upgrade a version 3.0 or 3.1 .sdf file to version 3.5 with the upgrade.exe program that is part of the MS SQL Server Compact installation.

## Using SQL Server Management Studio or Visual Studio

If you are going to use the SQL Server Management Studio or Visual Studio to create or access SQL Server Compact databases, you must have .NET Compact Framework v2.0 or higher installed. On Windows Mobile 5 devices, a lower version is installed as part of the operating system, so you must download and install version 2.0 or higher. On Windows Mobile 6 devices, version 2.0 is installed as part of the operating system, so you dont need to do this.

To find out which version of the .NET Compact Framework is installed on your device, run \Windows\cgacutil.exe. 

![Note icon](../images/note_icon.gif)Note: The Express edition of SQL Server Management Studio does not support connecting to a SQL Server Mobile/Compact database; only the SQL Server Management Studio that is installed as part of SQL Server 2005 or 2008 can be used.

When installing the .NET Compact Framework, your Mobile device must be connected to the workstation via ActiveSync (or Mobile Device Center) so that it can be installed onto the device. Afterwards, you can go to ActiveSyncs Add/Remove Programs to install it on other mobile devices, if needed

## Using Merge Replication

Merge Replication enables you to synchronize your MS SQL Server Mobile/Compact with an MS SQL Server database. To use Merge Replication, you must have IIS (Internet Information Services) installed on your Windows Workstation, and you must download and install SQL Server 2005 Compact Edition Server Tools (for 3.0 & 3.1) or SQL Server Compact 3.5 Server Tools (for 3.5). For more information, see [Merge Replication](mergeReplication.md).

**Subtopics**

  * [Install MS SQL Server Mobile/Compact Edition](installMSSQLCompactEdition.md)  

**Related Information**  

[Install MS SQL Server Mobile/Compact Edition](installMSSQLCompactEdition.md)