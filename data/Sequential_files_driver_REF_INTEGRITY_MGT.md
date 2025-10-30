[📋 Table of Contents](../toc.md)

---

# Database Integrity Support on SEQ

Referential integrity is handled by Uniface. 

## commit and rollback

The commit and rollback Proc instructions are not supported. 

Two-phase commit is not supported. 

## Locking

It is not possible to lock a sequential file. Consequently, it is inadvisable to use this connector in a multiuser environment.