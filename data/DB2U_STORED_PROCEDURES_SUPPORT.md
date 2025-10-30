[📋 Table of Contents](../toc.md)

---

# DB2 Service Stored Procedures

DB2 service stored procedures can be invoked by creating a Uniface signature and using the activate Proc instruction.

To create and activate a stored procedure in a DB2 database:

  1. Create the procedure in DB2. 

For rules on defining and invoking a stored procedure within DB2, refer to the DB2 Application Programming Manual. 

  2. In Uniface, create a Stored Procedure signature to represent the stored procedure. 

Uniface supports Unicode in stored procedure parameters. Parameters with type GRAPHIC can be used to pass UTF16 data to and from a stored procedure. Parameters with type CHAR can be used to pass UTF8 data to and from a stored procedure as long as$DEF_CHARSET is UTF8. Ensure that the signature of the procedure uses the corresponding Uniface data type. .

  3. Make the stored procedure signature available to the Uniface Server or application that is to run the stored procedure. 

Depending on the location of the compiled signature, you can copy it to the target location or UAR, or you can generate udesc.urr and move it to the target location via the deployment utility, FTP, or some other means.

  4. Add the $SSP path to your assignment file:
         
         $DB2  DB2:Server:DatabaseName|DB2User|DB2Password 
         $SSP  $DB2

The Server parameter is optional.

  5. Invoke the stored procedure via the activate Proc statement. 

For example:
         
         activate "MYSCHEMA".mystoredproc("A", $2)

This runs the stored procedure name mystoredproc, residing in schema MYSCHEMA and defined by signature MYSCHEMA, passing one input parameter A and one output parameter $2.

For compatibility with U2.3 connector, it is also possible to invoke stored procedures using the call SQL instruction. For more information, see Calling Stored Procedures from SQL..

**Subtopics**

  * Calling Stored Procedures from SQL  
DB2 does not support dynamic use of the CALL SQL statement. However, the connector allows the use of CALL in the Uniface Proc language and in the SQL workbench. The sql Proc statement is used to pass a CALL statement and parameters. 

**Related Information**  

Service Stored Procedures (SSPs)

Define Signatures for Service Stored Procedures

Support for Unicode in DB2 Connector