[📋 Table of Contents](../toc.md)

---

# Referential Integrity Management for DB2

DB2 allows referential integrity constraints to be defined only on the primary key of a parent table (the one entity). Uniface allows relationships to be defined on both primary and candidate keys. DB2 does not support referential integrity on candidate keys, so Uniface must maintain the constraints if your application has any relationships defined on candidate keys.

![Note icon](../images/note_icon.gif)Note: Constraint names are limited to 18 bytes.

**Subtopics**

  * [Locking Support on DB2](DB2U_LOCKING_CONSID.md)  
Full Uniface locking support (optimistic, cautious, and paranoid) is available.
  * [Commit/Rollback Support on DB2](DB2U_COMMIT_ROLLBACK_CONSID.md)