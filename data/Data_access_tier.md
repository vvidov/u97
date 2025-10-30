[📋 Table of Contents](../toc.md)

---

# Data Access Tier

The data access tier provides access to the databases and storage devices used by a three-tier application. It is responsible for retrieving data and transforming it into a suitable format for the rest of the application.

The data access tier functionality is provided by the Uniface infrastructure and consists of:

  * Physical database structures captured in the relational application model model 

  * DBMS drivers that encapsulate physical data access 

The data-access tier passes data to the business logic tier using a standard data interchange format. This hides the complexity of the data storage medium from the business and presentation tiers. As a result, Uniface is platform- and location independent. 

Uniface provides comprehensive support for a wide range of databases and distributed architectures. The Uniface infrastructure of database drivers combined with the Uniface Router provides a complete data tier for Uniface applications. 

**Related Information**  

Uniface Router