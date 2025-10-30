[📋 Table of Contents](../toc.md)

---

# Implementing Referential Integrity in the Database

You can implement referential integrity in the database used by your application or the Repository.

  1. Generate the SQL scripts for your application model using the SQL Integrity Utility. 

Choose the options:

     * Enforce Referential Integrity Constraints in DBMS

     * [Check relationship constraints](CHECK_RELATIONSHIP_CONSTRAINTS.md "Specify whether the driver generates an SQL file to check the consistency of the database, based on the relationships defined in the application model.")

  2. Run the check relationships script.

  3. Run the DBMS-specific SQL scripts provided by Uniface to check the referential integrity in the Uniface system tables.

  4. Investigate and resolve any reported violations of referential integrity.

  5. Run the SQL scripts to enforce referential integrity constraints and database triggers.

  6. Run the DBMS-specific SQL scripts provided by Uniface. These scripts are supplied with the Uniface installation kit for building the Repository in various DBMSs.

  7. Configure the connector for DBMS referential integrity support.

See the relevant connector documentation for your DBMS connector.

**Related Information**  

Create Script Utility

[Generating Referential Integrity Scripts](CREATING_REFERENTIAL_INTEGRITY_SCRIPTS.md)

Database Connectors

Ensuring Referential Integrity