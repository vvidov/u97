[📋 Table of Contents](../toc.md)

---

# Database Integrity Support on RMS

Full Uniface locking support (optimistic, cautious, and paranoid) is available. The default is cautious locking

## read/lock 

Uniface immediately locks the record when it is read with read/lock. 

![Caution icon](../images/caution_icon.jpg)Caution:

Optimistic locking can result in incomplete transactions if you try to store records and RMS finds that another user has updated some of the data which you have retrieved in the meantime. This can happen because RMS does not recognize commit or rollback. 

## commit and rollback

The commit and rollback Proc instructions are not supported by RMS. The commit causes RMS to release all locks, and rollback does nothing. 

Two-phase commit is not supported. 

**Related Information**  

[Locking Strategies](Locking_strategies.md "Locking means protecting one or more rows from being overwritten by other users while you are working with those rows. Working with rows can be defined as either the simple act of reading those rows from the database, or the act of modifying those rows after retrieving them and before storing, or the act of storing those modified rows. The state that initiates locking depends on the type of locking which has been applied or defined.")

[read](read_1.md "Fetch an occurrence of the hitlist.")