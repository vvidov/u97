[📋 Table of Contents](../toc.md)

---

# Create an IIS Virtual Directory for Merge Replication 

  1. Start the Configure Web Synchronization Wizard.

     * For version 3.5, go to Start ► All Programs ► Microsoft SQL Server Compact 3.5 ► Configure Web Synchronization Wizard

     * For versions 3.0 / 3.1, go to Start ► All Programs ► Microsoft SQL Server 2005 Mobile Edition ► Configure Web Synchronization Wizard. 

  2. In the wizard, select SQL Server Compact or SQL Server Mobile Edition, as appropriate. 

  3. In the next dialog, select Create a new virtual directory. 

  4. In the tree view below, expand the (local computer) node, and then the Web Sites node. Select the Default Web Site (or any other website that you may have configured in IIS and want to use; by default there is only Default Web Site), then click Finish. 

  5. In the next dialog, enter the virtual directory name in the Alias field, for example `SqlServerMerge`. This name will be used in the URL of the subscription. You can leave the Path field as-is, or change to a different location, according to your needs. Click Next.

  6. In response to the prompts whether to create the directory, and whether to copy and register the SQL Server Compact Server Agent, answer Yes to both questions. 

  7. In the next three dialogs you can specify security settings according to your needs. 

In the third dialog, Anonymous Access, specify that the virtual directory will be used for SQL server merge replication with a UNC snapshot share. 

Specify the location of the snapshot share (which you specified when you created the merge publication), in the form of a UNC path like this:` \\machinename\sharename`, instead of a normal path. 

If you need to look up this location, in SQL Server Management Studio, right-click the merge publication, choose Properties, then the Snapshot page to see where the snapshots are located. 

  8. On the next screen, review the summary information, then click Finish to create the virtual directory in IIS. 

You can now start the IIS management console to check that you have actually created the virtual directory, and that the right dll file is there: sqlcesa30.dll for version 3.0 and 3.1, sqlcesa35.dll for version 3.5.