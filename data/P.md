[📋 Table of Contents](../toc.md)

---

# P

Use Ingres stored procedures. 

USYS$INS_PARAMS P

## Use

Cannot be used with the U4.0 INS connector and a TM-enabled path. 

## Description

This connector option lets you specify that Uniface uses stored procedures for the following operations: 

  * Insert 

  * Update 

  * Delete 

  * Lock 

You can generate stored procedures on the fly or by using the Create Table utility. A stored procedure consists of one or more SQL statements which have already been compiled. 

Using stored procedures provides better performance than using the equivalent SQL statements, for the following reasons: 

  * Less data communication to the Ingres DBMS engine. 

  * The stored procedure is parsed only once. 

  * A stored procedure does not need an SQL statement in the connector. 

The INS connector does not use stored procedures for Select or Fetch operations. 

## Example: Stored procedure for the deletion of a row in a table.

    CREATE PROCEDURE visits_D
    (
    relsname char(20) not null, /* Parameter list */
    persname char(40) not null,
    visdate date not null
    ) AS
    BEGIN
    DELETE FROM visits /* SQL statement */
    WHERE relsname = :relsname
    AND persname = :persname
    AND visdate = :visdate;
    /*
    Error detection */
    IF iierrornumber = 0 AND iirowcount = 0 THEN
    RETURN 100;
    ENDIF;
    RETURN :iierrornumber;
    END