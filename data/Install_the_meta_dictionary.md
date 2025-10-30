[📋 Table of Contents](../toc.md)

---

# Install the Meta Dictionary

Install the meta dictionary if the DICT application model is installed in the Sybase database. 

  1. Run the script syb4xext.sql, or disable the procs using USYS$SYB_PARAMS = [disable procs](disable_procs.md "Disable the use of all stored procedures.").

  2. Drop the referential integrity controls from DICT by running the SQL script syb4xdd.sql.

  3. Set the [dbms ri](dbms_ri.md "Enable Sybase referential integrity controls.") SYB connector option off.

  4. Install the meta dictionary using the /ins meta command line switch.

  5. Execute the SQL script syb4xdv.sql to check the referential integrity of DICT in the database.

  6. Reinstall referential integrity controls in the DBMS for DICT by running the syb4xdc.sql SQL script.

  7. If required, set the dbms ri connector option on.

**Related Information**  

/ins