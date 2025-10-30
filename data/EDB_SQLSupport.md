[📋 Table of Contents](../toc.md)

---

# EDB SQL Support

EDB does not have a DDL (Data Definition Language) or a DML (Data Manipulation Language) so the sql Proc statement cannot be used to have EDB execute queries or create tables. However, the EDB connector provides some statements for use with the sql statement which can be used to retrieve information from a volume or a database.

These statements are useful if you need to create an application that accesses third-party EDB databases such as that used by Microsoft's Contacts application.

**Subtopics**

  * [error](EDB_error.md)  
Returns the text message that belongs to a database error code.
  * [info](EDB_info.md)  
Returns information about the specified EDB database.
  * tables  
Returns a list of all the databases in the current volume.