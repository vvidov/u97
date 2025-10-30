[📋 Table of Contents](../toc.md)

---

# Data Retrieval on Microsoft SQL Server

The MSS connector fully supports the read and selectdb Proc statements, with some restrictions. 

The stepped hitlist mechanism is fully supported. By default, ten hits are selected per step. This can be overruled by the connector option step size. 

## read

The read statement is fully supported, including the where and order by clauses, and the offset option.

When using the where clause, all text between the double quotation marks ("") is inserted into the generated select statement literally as entered. 

To guarantee that a specific order is returned, use the order by clause. You cannot include further Text and Image fields in the order by qualifier. MS SQL does not support the creation of views that include the order by clause, but when a view is created, you can use this clause to access the tables. 

If you experience poor performance when using order by on a large table, consider using the [keysetcursor](keysetcursor.md "Set the cursor type to SQL_CURSOR_KEYSET_DRIVEN to improve performance when using the order by clause on large tables.") connector option to specify the cursor type SQL_CURSOR_KEYSET_DRIVEN. 

## selectdb

The use of selectdb functions is restricted for some fields. 

Table 1. MS SQL Fields and Restrictions Using selectdb Functions MS SQL field  |  max  |  min  |  sum  |  ave  |  count   
---|---|---|---|---|---  
Bit  |  No  |  No  |  No  |  No  |  Yes   
Text  |  No  |  No  |  No  |  No  |  No   
Image  |  No  |  No  |  No  |  No  |  No   
Binary  |  Yes  |  Yes  |  No  |  No  |  Yes   
Varbinary  |  Yes  |  Yes  |  No  |  No  |  Yes   
Char  |  Yes  |  Yes  |  No  |  No  |  Yes   
Varchar  |  Yes  |  Yes  |  No  |  No  |  Yes   
Datetime  |  Yes  |  Yes  |  No  |  No  |  Yes   
Date1 |  Yes  |  Yes  |  No  |  No  |  Yes   
Smalldatetime  |  Yes  |  Yes  |  No  |  No  |  Yes   
Numeric  |  Yes  |  Yes  |  Yes  |  Yes  |  Yes   

**Related Information**  

[Data Retrieval](DBMS_driver_logic_when_retrieving.md "Every DBMS connector recognizes the same set of connector I/O requests. When retrieving data from the database, Uniface selects the required data with the Select connector request, and fetches it into the component with the Fetch connector request. Uniface uses the Select request to create a partially built hitlist called a stepped hitlist.")

[Data Retrieval Support](DataRetrievalSupport.md "In response to read and selectdb Proc instructions, Uniface issues connector requests to select data into a hitlist and fetch it into the calling component. Special considerations and restrictions may apply for some databases.")

Stepped Hitlists

[Data Paging in Web Applications](DataPaging.md "Data paging is a mechanism for grouping records retrieved from a database into discrete chunks \(data pages\), each one displaying a limited number of records. It limits the number of records fetched from the database, even when a large number of records match the query, thereby providing better performance.")

read

selectdb

____________________

1|  Only for mapping=23 on Microsoft SQL Server 2008 and higher  
---|---