[📋 Table of Contents](../toc.md)

---

# total time

Total time query optimization. 

USYS$RDB_PARAMS = total time

USYS$RDB_PARAMS = Q

## Use

The fast first (F) and total time(Q) connector options are mutually exclusive. 

## Description

The Rdb query optimizer can be influenced by selecting a retrieval strategy. There are two possibilities, optimization for fast first retrieval and optimization for the total time for the retrieval. 

The fast first row strategy benefits applications that need to establish the existence of a few rows that satisfy the query or to read a few rows that satisfy the query. The total time strategy benefits applications such as batch jobs that can wait for the first row to be returned and applications that require a minimum total retrieval time. 

If neither the F or Q connector option is set, the connector examines the information from Uniface. If Uniface wants to process the entire hitlist, the connector selects total time optimization. In all other cases the connector selects fast first optimization. 

**Related Information**  

[fast first](fast_first.md "Fast first query optimization.")