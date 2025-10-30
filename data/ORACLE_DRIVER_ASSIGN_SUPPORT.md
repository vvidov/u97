[📋 Table of Contents](../toc.md)

---

# Using Oracle for the Repository

Oracle is a good DBMS to use for the Uniface Repository. In other words, $IDF, $UUU, and $SYS can all be assigned to Oracle. 

You must, however, consider the following when storing the Application Objects Repository (Repository) in Oracle:

  * Use the SQL scripts provided with the installation kit to create the Repository in Oracle. 

  * The dictionary uses variable-length storage techniques with platform-specific data formats. For this reason, you must install Uniface with the independent byte order option set if you want to access the dictionary via SQL*Net. 

  * You can store the Repository in Oracle only when the default packing code mapping of the connector is used. The connector option disable segmented fields can be set, as there are no segmented fields in the dictionary. The connector option map fixed length to variable can be set, but you must then review and edit the ora6xdt.sql, ora4xdt.sql or ora3xdt.sql file before creating the repository. 

  * Uniface assigns a special meaning to some characters in Varchar2, Char and Long fields in the Repository. Uniface does not work correctly if these characters are corrupted when Oracle converts character data between character sets. 

Define the Oracle client character set to avoid this problem. You can do this by using the Oracle NLS_LANG environment variable. 

  * To improve performance, it is recommended that (if your system setup can support it) you allow the ORA connector to open between 150 and 250 cursors when accessing the repository in Oracle. The amount you need depends on how extensively you use the features of Uniface Eight. When you test forms in Uniface Eight, you may want to allow extra cursors for the tables accessed by those forms. This is only necessary if you access the test data on the same logon path as the Repository. 

You can use the $E6_BASEDATE assignment setting to store 0-1-0000 for empty Time and DateTime fields. The format is as follows: 

    [SETTINGS]
    $E6_BASEDATE 0000

**Related Information**  

[disable segmented fields](disable_segmented_fields.md "Disable BLOB support. Map fields with segmented interface into the variable portion of the record.")