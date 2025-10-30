[📋 Table of Contents](../toc.md)

---

# SQL Scripts for Oracle

To use the Create Table script (oraVrdt.sql) with some connector options set, you must first edit the script.

If you use with the following connector options, you must review and edit the oraVrdt.sql file as follows:

  * [disable packages](disable_packages.md "Do not generate or use stored packages.")remove the CREATE OR REPLACE PACKAGE statements from the file, or just ignore the packages. If the Oracle server does not have the Procedural Database option, you must remove the CREATE or REPLACE PACKAGE statements. 

  * [map fixed length to variable](map_fixed_length_to_variable.md "Map all character strings to Varchar2. Do not use Char.")change all Char columns to Varchar2. 

  * [disable hint first_rows](disable_hint_first_rows.md "Do not generate the optimizer hint FIRST_ROWS.")remove the hint from the package bodies in the file, or just ignore the hints. 

You can set all other connector options when using oraVrdt.sql.