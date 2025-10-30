[📋 Table of Contents](../toc.md)

---

# Define Stored Procedure Components

After creating a store procedure, you need to define its signature in Uniface.

  1. Develop and thoroughly test the DBMS stored procedure. 

For information on DBMS-specific implementation and operation requirements, see the relevant DBMS driver information.

  2. In the Signature Editor, created a new modelled component. Select Stored Procedure Component as the implementation type.

  3. Define the operations (and their parameters) associated with the stored procedure. Optionally, enter comments for internal documentation purposes in the appropriate Comment fields.

  4. Ensure that the stored procedure component is defined as stateless. This is necessary because a stored procedure is called as a global operation, and not as a single instance.

  5. Select File ► Compile Signature.

**Related Information**  

Naming Specifications for Service Store Procedures

SQL and Stored Procedures Support

[Define Signatures for Service Stored Procedures](DefineSignatureForStoredProcedures.md "Create a signature for a service stored procedure, in which one or more stored procedures are represented to Uniface as operations.")