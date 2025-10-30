[📋 Table of Contents](../toc.md)

---

# disable hint first_rows

Do not generate the optimizer hint FIRST_ROWS. 

USYS$ORA_PARAMS = disable hint first_rows

USYS$ORA_PARAMS = dhfr

## Description

By default, Uniface generates the optimizer hint first_rows for appropriate situations. The generated hint is also included in the SQL statements in the stored packages. Using hints in certain situations can have a negative impact on performance. 

If the disable hint first_rows option is set, Uniface does not include the hint in the stored packages. This is true for the Create Table utility and when creating packages on the fly. 

If you want to include the hint in some packages but not in others, you can do so by running the Create Table utility for individual tables and selectively setting the disable hint first_rows option. 

**Related Information**  

Oracle Stored Packages