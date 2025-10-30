[📋 Table of Contents](../toc.md)

---

# Data Retrieval on RMS

## Stepped Hitlist

Supported. Each step returns ten hits. 

## u_where 

Uniface or the RMS connector performs the selection in all circumstances. 

The table shows how to handle the u_where construction: 

Table 1. u_where Construction for RMS u_where construction  |  How handled   
---|---  
u_where Field= Value |  If the field is indexed, RMS connector selects, otherwise Uniface reads in the whole file and selects.   
u_where Field= Field |  Uniface reads in the whole file and selects.   
u_where Field </>/<=/>= Value |  If the field is indexed, RMS connector selects all records starting from the lowest value and stops with the highest value; Uniface then selects hits from this subset ofrecords.   
u_where Field </>/<=/>= Field.  |  Uniface reads in the whole file and selects.   
  
## Retrieve Sequential Trigger

Not supported. 

## SQL

The sql statement and the SQL Editor are not supported. 

**Related Information**  

[Data Retrieval](DBMS_driver_logic_when_retrieving.md "Every DBMS connector recognizes the same set of connector I/O requests. When retrieving data from the database, Uniface selects the required data with the Select connector request, and fetches it into the component with the Fetch connector request. Uniface uses the Select request to create a partially built hitlist called a stepped hitlist.")

[Data Retrieval Support](DataRetrievalSupport.md "In response to read and selectdb Proc instructions, Uniface issues connector requests to select data into a hitlist and fetch it into the calling component. Special considerations and restrictions may apply for some databases.")

Stepped Hitlists