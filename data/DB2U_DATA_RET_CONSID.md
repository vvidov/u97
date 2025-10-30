[📋 Table of Contents](../toc.md)

---

# Data Retrieval on DB2

There are some limitations on retrieving data with the asterisk (*) wild card in a retrieve profile. 

## Stepped Hitlist

The stepped hitlist mechanism is fully supported. By default, 10 hits are selected per step. This can be overruled by the connector option step size.

## read

The following clauses of the read Proc statement are supported, with the indicated restrictions: 

  * offset option for data paginationsupported for the DB2 U4.0 connector and higher. 

  * where clausefully supported. All text between the double quotation marks (") is inserted in the generated select statement. 

## Using the offset Option

On Windows or Unix, to use the offset option in the read statement, you need to configure the DB2 server to support the SQL LIMIT and OFFSET keywords.

To do so, set DB2_COMPATIBILITY_VECTOR to MYS or 4000; for example: dbset DB2_COMPATIBILITY_VECTOR=4000. Then stop and start the DB2 server (db2stop and db2start). For more information, consult the DB2 documentation.

**Subtopics**

  * Field Subsetting in DB2  

**Related Information**  

Data Retrieval

[Data Retrieval Support](DataRetrievalSupport.md "In response to read and selectdb Proc instructions, Uniface issues connector requests to select data into a hitlist and fetch it into the calling component. Special considerations and restrictions may apply for some databases.")

read

Field Subsetting in DB2