[📋 Table of Contents](../toc.md)

---

# Migrating to Uniface 9

If your existing version of Uniface is older than version 9.1, you need to migrate (rather than upgrade). 

Migration is required when changes have been made to the Repository, such as the addition of new fields and tables. This is normally the case between major releases (version 8 to 9), but not between minor releases (9.6 to 9.7). In this case, you can usually upgrade to the new release by installing the new version and configuring it to use the existing Repository. Any changes that are then required, are automatically applied. For more information, see Upgrading From a Previous Release of Uniface 9..

To migrate to Uniface from a previous version of Uniface, you need to take the following general steps. For more information, see [Migrating to Uniface 9](MigrateFromUniface8toUniface9.md "Uniface provides a customizable utility for migrating the Repository from Uniface 8 to 9.")..

  1. Install Uniface and configure it to use the database connector for your DBMS. For details, see the Uniface Installation Guide for Windows (common\doc\unInstallWinVersion.pdf).

  2. Prepare to migrate.

For example, notify users, back up the database, and so on. The exact steps depend on the type and size of your application.

  3. Export data from the existing Repository. 

  4. Import data into the new Uniface repository. 

  5. Perform additional steps that may be required, depending on the product.

**Related Information**  

Upgrading From a Previous Release of Uniface 9