[📋 Table of Contents](../toc.md)

---

# Upgrade to Row-Level, Data Pages, and All Pages Locking

To use row-level, data pages, or all pages locking, do the following:

  1. Add the row level locks, datapages locking, or allpages locking connector options to your assignment file.

  2. Add the upgrade locks, upgrade dpl, or upgrade apl connector option to your assignment file, for row-level locking, data pages locking, and all pages locking, respectively.

  3. Run the Create Table utility on all user models, and run the SQL scripts generated.

  4. Remove the upgrade locks, upgrade dpl, or upgrade apl connector option from your assignment file.

  5. Stop and restart the Sybase SQL Server.

**Related Information**  

[row level locks](row_level_locks.md "Create tables with row level locking.")

[datapages locking](data_pages_locks.md "Create tables with data pages locking.")

[allpages locking](all_pages_locks.md "Create tables with all pages locking.")

[upgrade locks](upgrade_locks.md "Upgrade locking for existing tables to data pages, all pages, or row-level locking.")