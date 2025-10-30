[📋 Table of Contents](../toc.md)

---

# SQL Support on Ingres 

The sql Proc command and SQL Editor are supported. 

## Restrictions

You are advised not to use the SQL Editor when transactions are open, or when you have a partially built hitlist, because you run the risk of a lock time-out occurring, which truncates your hitlist. 

Although you can execute an SQL stored procedure with parameters from the SQL Editor (or from an sql Proc command), no value is returned in $status. 

If it is necessary for Ingres to return a value to $status, use the connector option X. This also prevents you from executing SQL statements with parameters from SQL Edit (or from an sql Proc command). 

![Caution icon](../images/caution_icon.jpg)Caution:

Never use Ingres SQL commit or rollback statements in the SQL Editor (or from an sql Proc command) when you are also currently working with a form. Doing so bypasses the connector administration and makes open cursors and statements nonvalid. 

When retrieving data from the SQL Editor for fields with Decimal data storage format, only the first 15 digits are displayed. To retrieve the true contents of fields stored as Decimal, use the conversion function CHAR () in your SQL statement. For example: 

    SELECT CHAR(f) FROM ent1

When inserting or updating data from SQL Edit for fields with Decimal data storage format, only the first 15 digits are stored. To insert or update more then 15 digits in a field stored as Decimal, end your digit string with a period. For example: 

    UPDATE ent1 SET pk=1234567890123456789012345678901.

Defining a field that uses the Decimal storage format with the correct scaling in Uniface allows you to use the DECIMAL() conversion function to insert or update more than 15 digits in that field. For example: 

    INSERT INTO ent1 pk VALUES(DECIMAL(pk,23,4))

When using the ORDER BY SQL clause with DECIMAL fields from within the SQL Editor, use the conversion function CHAR() for the field you are ordering by, and repeat the name of this field in your SELECT statement to prevent the data from being sorted in ASCII sequence order instead of the numeric order. For example: 

    SELECT CHAR(pk), pk FROM ent1 ORDER BY pk

You must also use the conversion function CHAR() when using the SQL WHERE clause. For example: 

    SELECT CHAR(pk), f FROM ent1 WHERE pk=DECIMAL("1",5,0)