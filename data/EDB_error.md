[📋 Table of Contents](../toc.md)

---

# error

Returns the text message that belongs to a database error code.

sql "error ErrorNumber"

## Return Values

If the error code is greater than 0, it indicates the database has detected an error and is returned in $dberror. If it is less than 0, the connector has detected the error and it is returned in $status.