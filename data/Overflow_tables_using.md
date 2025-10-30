[📋 Table of Contents](../toc.md)

---

# Overflow Tables 

In some circumstances, Uniface splits occurrences of entities, physically storing the entity occurrence in a base table and an overflow table. For every record at the model level, Uniface creates one record in the base table and as many records as needed in the overflow table. 

The base table contains all the fixed-length fields plus the first part of the variable data in the occurrence. (The amount of variable-length data that is maintained in the base table depends on the DBMS in use.) The overflow table contains the primary key from the base table, and the the rest of the variable-length data. The name for an overflow table consists of the same name as the lowercase entity name with the prefix o. 

Uniface automatically creates overflow tables in the following circumstances: 

  * When the entity contains one or more fields defined using variable-length techniques (packing codes C* and so on) 

  * When the entity contains one or more fields defined using segmented string fields (packing codes SC* and so on), and the DBMS for that entity does not support this feature 

  * When the data size of the occurrence being written is larger than the maximum size supported by the DBMS in use 

The Uniface connector interface automatically performs all the I/O needed to create and maintain overflow tables and to store and retrieve occurrences from it. 

![Caution icon](../images/caution_icon.jpg)Caution:

If overflow tables are created, remember to back them up with the rest of your data. 

![Note icon](../images/note_icon.gif)Note:  The overflow mechanism is a technical encoding for larger amounts of data and is not transparent for other applications. When transparency is required, and your database supports segmented fields such as BLOBs, use them instead. For more information, see Segmented Fields: String Packing Codes (SC and SU).

**Subtopics**

  * [Format of Overflow Tables](Overflow_tables_format.md)  
Uniface overflow tables are in a format that only Uniface can understand. If you use a non-Uniface product to access the data, the product must be configured to understand overflow tables.