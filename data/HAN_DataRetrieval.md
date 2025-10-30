[📋 Table of Contents](../toc.md)

---

# Data Retrieval  in SAP HANA

The HAN connector fully supports the read and selectdb Proc statements, with some restrictions. 

## selectdb

When using the avg function in a selectdb Proc statement, the result is rounded by Uniface rather than SAP HANA.

## Stepped Hitlists

The stepped hitlist mechanism is fully supported. By default, ten hits are selected per step. This can be overruled by the connector option step size. 

## Data Paging

In web applications, it is possible to use the database's data paging functionality. To do so, you can use the read statement's order by clause, with the maxhits and offset options. For more information, see read and [Data Paging in Web Applications](DataPaging.md "Data paging is a mechanism for grouping records retrieved from a database into discrete chunks \(data pages\), each one displaying a limited number of records. It limits the number of records fetched from the database, even when a large number of records match the query, thereby providing better performance.").