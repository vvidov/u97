[📋 Table of Contents](../toc.md)

---

# Upgrade from the Rdb U2.x to the Rdb U4.1 Connector

When upgrading to the U4.1 connector the following connector options are required: 

  * upgrade modules or M

  * upgrade integrity

To upgrade the connector:

  1. Set the connector options upgrade modules and upgrade integrity in the USYS$RDB_PARAMS assignment.

  2. Run the Create Table utility for the tables associated with the modules you want to upgrade. 

The Create Table utility creates a SQL script file (for example, CTU.SQL). The SQL script file only contains the SQL statements to upgrade the modules. It does not contain the SQL statements to create the tables and indexes.

  3. Run the Create Script utility to generate SQL scripts to: 

     * Enforce referential integrity constraints in DBMS (for example, CREATE_RI.SQL).

     * Drop referential integrity constraints in DBMS (for example, DROP_RI.SQL).

  4. Invoke the Rdb SQL utility and attach your database.

  5. Run the CTU.SQL script from step 2 to enable your tables to have stored modules.

  6. Run the DROP_RI.SQL script from step 3 to drop the referential integrity rules from the U2.x connector.

  7. Run the CREATE_RI.SQL script from step 3 to create the referential integrity rules for the U4.1 connector.

  8. Commit all changes.

Your tables from the Rdb U2.x connector are now compatible with the Rdb U4.1 connector.

## What to Do Next

After upgrading, remove the connector options and generate the SQL files needed to recreate the foreign key rules.