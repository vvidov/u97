[📋 Table of Contents](../toc.md)

---

# T

Set the default storage type for table creation. 

USYS$INS_PARAMS TType

## Arguments

Typestorage type for tables to be created;one of: ISAM, HASH, HEAP, HEAPSORT, BTREE, or DEFAULT. 

For a description of these storage types, see your Ingres documentation. 

## Description

If you do not use this connector option, all tables are created with the default storage type BTREE. 

If DEFAULT is specified, no modify table statement is generated. Therefore, all tables are created with the current Ingres default storage type. This applies to both tables created with the Create Table Utility, as well as tables created on the fly. 

Indexes are always created with the default ISAM storage type. With the exception of the HEAP and HEAPSORT storage types, all storage structures are created unique on primary key. 

No error checking is performed on the type you specify. Therefore, if you specify a nonvalid type, nonvalid SQL is generated.