[📋 Table of Contents](../toc.md)

---

# Naming Rules on ODBC

The format for index names depends on the value of the [key syntax](key_syntax.md "Specify the syntax of indexes and primary keys.") connector option. If the data source is not a DOS file, the format is:

I_TableName_IndexNumber

  * TableNamename of the Uniface entity

  * IndexNumbernumber of the index 

The following rules apply:

  * Letters, numbers, dollar signs ($), and underscores (_) are allowed, but the first character must be a letter. 

![Note icon](../images/note_icon.gif)Note:  Uniface accepts only uppercase names in the application model definition. 

  * If the data source is a DOS file, the format of the index name is indxnnnn, where nnnn is a incremental value starting at 0001.

  * You may not use any of the DBMS reserved words for the names of entities or fields. These reserved words are listed in the DBMS documentation. Table names must also comply with Uniface rules. The same rules apply to field names as for tables.