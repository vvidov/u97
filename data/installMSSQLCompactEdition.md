[📋 Table of Contents](../toc.md)

---

# Install MS SQL Server Mobile/Compact Edition

  1. Download MS SQL Server Compact Edition 3.1, MS SQL Server Compact 3.5, SQL Server Compact 3.1 or 3.5 Server Tools, and .NET Compact Framework at no cost from the Microsoft download site ( and msdn.microsoft.com/en-us/netframework/aa497280.aspx.

  2. Install the MS SQL Server Compact Edition on your Windows workstation, according to the site directions.

After installation, a directory will have been created on your system drive, under the Program Files folder, which is called Microsoft SQL Server 2005 Mobile Edition if it is version 3.0, or Microsoft SQL Server Compact Edition if it is version 3.1 or 3.5. There you will find a number of CAB files that you need to transfer to your Mobile device and install. The CAB files you need are the following:

Version |  CAB File |  Location  
---|---|---  
3.0 |  sqlce30.ppc.wce5.armv4i.CAB |  C:\Program Files\Microsoft SQL Server 2005 Mobile Edition\Device\Mobile\v3.0\wce500\armv4i  
sqlce30.repl.ppc.wce5.armv4i.CAB  
3.1 |  sqlce30.ppc.wce5.armv4i.CAB |  C:\Program Files\Microsoft SQL Server Compact Edition\v3.1\SDK\bin\wce500\armv4i  
sqlce30.repl.ppc.wce5.armv4i.CAB  
3.5 |  sqlce.ppc.wce5.armv4i.CAB |  C:\Program Files\Microsoft SQL Server Compact Edition\v3.5\Devices\wce500\armv4i  
sqlce.repl.ppc.wce5.armv4i.CAB  
  
  3. Transferr these CAB files onto your mobile device and install them. 

You can now use Uniface to create and access MS-SQL Server Mobile/Compact databases of the installed version on your device.

**Related Information**  

MS SQL Server Mobile/Compact Installation