[📋 Table of Contents](../toc.md)

---

# Oracle Lite Installation Issues

To install Oracle Lite on a PDA, you must ensure that you have the correct version and patch level. You also need to ensure that you have specific Windows DLLS available on the PDA. 

Oracle has Oracle Lite 10g2 version 10.2.0.1.1 on their download site, but this version does not support Windows Mobile 5.0. Therefore, you need to download and install _Patch set 10.2.0.2.0_ , also known as patch 5047108. 

However, this installation does not include Windows Mobile 5.0 versions of any DLL or executable; the highest version is PocketPC 2003 (i.e. CE4.2x). You can only install these DLLS and executables if specific Windows CE DLLs are available on your device, otherwsie you must install the PocketPC 2000 versions. Consult the Oracle Lite patch documentation for details.

After installing Oracle Lite, you should have a running Mobile Server on your PC which you can log into using the Web browser. After installing on a PDA device, there are three new programs under Programs: Oracle DM, Oracle Msql and Oracle MSync.