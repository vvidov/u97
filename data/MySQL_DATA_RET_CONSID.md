[📋 Table of Contents](../toc.md)

---

# Data Retrieval on MySQL

The offset option, order by, and where clauses of the read Proc statement are supported, with some restrictions. 

## Stepped Hitlists

The stepped hitlist mechanism is fully supported. By default, 10 hits are selected per step. This can be overruled by the step size connector option. 

## read

The following clauses of the read Proc statement are supported, with the indicated restrictions:

  * offset option for data paginationsupported for the MySQL U3.0 connector and higher. 

  * where clausefully supported. All text between the double quotation marks (") is inserted into the generated select statement literally as entered. 

  * order byfully supported. An order by clause is used for ordering. To guarantee that a specific order is returned, use the read order by Proc statement. 

## selectdb

The order by clause is not supported in the Proc statement selectdb. MySQL does not support the creation of views which include the order by argument, but when a view is created, this clause can be used to access the view. 

The table shows the MySQL fields that have restrictions imposed while using the selectdb statement: 

Table 1. MySQL fields and restrictions when using the selectdb statement MySQL field  |  Max  |  Min  |  Sum  |  ave  |  count   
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