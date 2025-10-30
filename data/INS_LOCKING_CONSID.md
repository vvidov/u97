[📋 Table of Contents](../toc.md)

---

# Locking Support on Ingres

The INS connector fully supports optimistic, cautious, and paranoid locking. The default is cautious. You can override cautious locking for individual entities by defining optimistic locking in the entity definition of the Application Model or by using the [D](D.md "Set default locking to optimistic.") connector option. 

## Locking and the Hitlist

If you request a lock on an occurrence that is already locked by another user, the amount of time you wait depends on the value set for the Wn connector option. This can be an infinite amount of time or a set number of seconds beofre the lock is released.

Ingres closes the open select cursor when a lock time-out occurs, truncating the hitlist; occurrences that were not displayed prior to the lock time-out can no longer be fetched. Uniface does not inform you that the hitlist is truncated when a lock time-out occurs. However, when you attempt to obtain the next occurrence in the hitlist, Ingres returns a message that is placed in the message frame informing you that the select cursor is closed. If you disable the step hitlist mechanism, all occurrences are fetched, the entire hitlist is built, and the select cursor is closed, preventing hitlist truncation. Building the entire hitlist can affect performance. 

## Readlock and the Hitlist

The Ingres default for the readlock parameter is shared. This allows you to read an occurrence within an entity as long as the occurrence is not locked for an update. For more information on readlock and shared, see your Ingres documentation. 

If an occurrence is locked for an update, you cannot read this occurrence until the updating transaction is committed or rolled back. If you read an occurrence that is already locked by another user, the amount of time you wait depends on the value set for the Wn connector option. This can be an infinite amount of time or a set number of seconds before the request times out. 

If you attempt to read an occurrence that is already locked by another user and n is set to a positive integer, Uniface displays a message informing you that the occurrence is locked. The amount of time you wait before the message is displayed is equal to n seconds. Ingres closes the open select cursor when a lock time-out occurs, truncating the hitlist; occurrences that were not displayed prior to the lock time-out can no longer be fetched. To prevent this from occurring, Uniface sets the Ingres readlock parameter to nolock, which reduces resource usage and lock problems. 

If readlock is set to nolock, Ingres allows you to fetch an occurrence, even if that occurrence is locked for an update. This means that incorrect data for an occurrence could be displayed, if that occurrence is being updated by another user at that moment in time. For this reason it is advisable to keep update transactions short by issuing a commit after every update.