[📋 Table of Contents](../toc.md)

---

# Locking Support on Rdb

All locking types are supported: optimistic, cautious, and paranoid. Rows are locked either on record level or page level, depending on the query and the characteristics set by the DBA. 

Rows are unlocked when the commit or rollback statements are executed, when the application ends, or when the login path to Rdb is closed. 

The default locking type is optimistic. 

## read/lock 

Uniface immediately locks the record when it is read. 

## Special Considerations

On wildcard retrievals, the database usually locks the selected record or records on page level. Only when the selection exactly matches one record, can you be sure that the record is locked on record level only. If the current transaction state is READ ONLY, this is not a problem. If the current transaction state is READ WRITE, this can limit the concurrency of the table. 

Uniface uses primary keys to refer to records after building the stepped hitlist (if not using the select cache). When using the hitlist and primary key approach, locks are held at the record level, thus preserving concurrency as much as possible.