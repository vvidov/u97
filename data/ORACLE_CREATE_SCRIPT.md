[📋 Table of Contents](../toc.md)

---

# Create Script Utility for Oracle

The Create Script utility can be used to generate the SQL scripts required to perform the following: 

  * Create the DBMS referential integrity controls. 

  * Drop the DBMS referential integrity controls. 

  * Verify the referential integrity by checking for unlinked foreign keys which are not NULL. 

![Note icon](../images/note_icon.gif)Note:  The Create Script utility does not perform a referential integrity check on cascading and restricted relationships. This is because Oracle checks referential integrity constraints when the relationships are created. 

**Related Information**  

Create Script Utility