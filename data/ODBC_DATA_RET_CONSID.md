[📋 Table of Contents](../toc.md)

---

# Data Retrieval on ODBC

## Stepped Hitlists

The stepped hitlist mechanism is fully supported. By default, 10 hits are selected per step. This can be overruled by using the connector option step size. 

## where

The where clause of the read Proc statement is fully supported. All text between the double quotation marks (") is inserted into the generated select statement, literally as entered. 

**Related Information**  

[Data Retrieval](DBMS_driver_logic_when_retrieving.md "Every DBMS connector recognizes the same set of connector I/O requests. When retrieving data from the database, Uniface selects the required data with the Select connector request, and fetches it into the component with the Fetch connector request. Uniface uses the Select request to create a partially built hitlist called a stepped hitlist.")

[Data Retrieval Support](DataRetrievalSupport.md "In response to read and selectdb Proc instructions, Uniface issues connector requests to select data into a hitlist and fetch it into the calling component. Special considerations and restrictions may apply for some databases.")