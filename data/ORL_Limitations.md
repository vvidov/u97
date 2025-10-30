[📋 Table of Contents](../toc.md)

---

# Oracle Lite Limitations

## Database Objects

Oracle Lite does not support the following database objects, so any sql Proc trying to use them will fail: 

  * Clusters 

  * Database links 

  * Stored functions and procedures other than Java stored procedures 

  * Packages 

  * Profiles 

  * Rollback segments 

  * Snapshot logs 

  * Table spaces 

## Supported Version

It is important to have the right version and patch level of Oracle Lite. Oracle has Oracle Lite 10g2 version 10.2.0.1.1 on their download site, but this version does not support Windows Mobile 5.0. Therefore, you need to download and install _Patch set 10.2.0.2.0_ , also known as patch 5047108. 

**Related Information**  

[Oracle Lite Installation Issues](ORL_Installation.md "To install Oracle Lite on a PDA, you must ensure that you have the correct version and patch level. You also need to ensure that you have specific Windows DLLS available on the PDA.")