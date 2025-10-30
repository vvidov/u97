[📋 Table of Contents](../toc.md)

---

# sql92npw

Enable heterogeneous queries.

USYS$MSS_PARAMS sql92npw = on

## Description

By using sql92npw=on, the MS SQL Server connection attribute is set to SQL_AD_ON, which enables heterogeneous queries. 

The following is from the Microsoft MSDN documentation:

  * SQL_AD_ONThe connection uses SQL-92 default behavior handling of NULL, character data type padding, and warnings.

  * SQL_AD_OFFThe connection uses SQL Server-defined handling of NULL, character data type padding, and warnings.

For more information about SQL_AD_ON and SQL_AD_OFF, refer to the Microsoft MSDN documentation. 

If not specified, this option defaults to off.