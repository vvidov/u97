[📋 Table of Contents](../toc.md)

---

# Data Retrieval on solidDB

The SOL connector fully supports the read and selectdb Proc statements, with some restrictions. 

The stepped hitlist mechanism is fully supported. By default, 10 hits are selected per step. This can be overruled by the step size connector option For more information, see step size.. 

## read

The read statement is fully supported, including the where and order by clauses, and the offset option for data pagination.

When using the where clause, all text between the double quotation marks ("") is inserted into the generated select statement literally as entered. 

solidDB does not support the creation of views which include the order by argument, but when a view is created, this clause can be used to access the view. 

## selectdb

The use of selectdb functions is restricted for some fields. 

Table 1. solidDB Fields and Restrictions When Using selectdb  Solid Field  |  Max  |  Min  |  Sum  |  ave  |  count   
---|---|---|---|---|---  
Binary  |  Yes  |  Yes  |  No  |  No  |  Yes   
Varbinary  |  Yes  |  Yes  |  No  |  No  |  Yes   
Char  |  Yes  |  Yes  |  No  |  No  |  Yes   
Varchar  |  Yes  |  Yes  |  No  |  No  |  Yes   
Date  |  Yes  |  Yes  |  No  |  No  |  Yes   
Time  |  Yes  |  Yes  |  No  |  No  |  Yes   
Timestamp  |  Yes  |  Yes  |  No  |  No  |  Yes   
Decimal  |  Yes  |  Yes  |  Yes  |  Yes  |  Yes   

**Related Information**  

[Data Retrieval](DBMS_driver_logic_when_retrieving.md "Every DBMS connector recognizes the same set of connector I/O requests. When retrieving data from the database, Uniface selects the required data with the Select connector request, and fetches it into the component with the Fetch connector request. Uniface uses the Select request to create a partially built hitlist called a stepped hitlist.")

[Data Retrieval Support](DataRetrievalSupport.md "In response to read and selectdb Proc instructions, Uniface issues connector requests to select data into a hitlist and fetch it into the calling component. Special considerations and restrictions may apply for some databases.")

Stepped Hitlists

[Data Paging in Web Applications](DataPaging.md "Data paging is a mechanism for grouping records retrieved from a database into discrete chunks \(data pages\), each one displaying a limited number of records. It limits the number of records fetched from the database, even when a large number of records match the query, thereby providing better performance.")

[read](read_1.md "Fetch an occurrence of the hitlist.")

[selectdb](selectdb.md "Calculate aggregate values for specified fields in the database.")