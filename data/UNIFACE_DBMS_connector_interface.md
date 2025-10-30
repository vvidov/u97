[📋 Table of Contents](../toc.md)

---

#  Database Connector Interface

Uniface provides an API for building your own database connectors. 

The Uniface DBMS connector interface describes or specifies: 

  * Data structuresfor exchanging information between Uniface and the connector. The connector must conform to the semantics of the data structures and the associated protocols. See [Data Structures](Data_structures.md "Information is exchanged between Uniface and the connector by means of a set of data structures defined by Uniface. The connector must conform to the semantics of the data structures and the associated protocols."). 

  * Connector requestsfunction calls that must be implemented in the connector. Connector requests are recognized by every Uniface DBMS connector. Each request is identified by an alphabetic character, such as O for Open or S for Select. See [Database Connector Requests](Connector_requests.md "A database connector implements a set of generic Uniface requests for the underlying DBMS. Connector requests are well-defined tasks performed by the DBMS connector when it is called."). 

  * Service functionsfor exchanging information between Uniface and the connector, providing functionality required by Uniface, but not supported by the DBMS, and facilitating the development of a connector. See [Service Functions](Service_functions.md).

**Subtopics**

  * [Customized Database Connectors](UnifaceDatabaseConnectors.md)  
Uniface provides DBMS connectors for most industry-recognized relational database systems, but you can also build your own. The use of connectors to support I/O interaction with DBMSs enables a Uniface application to be independent of the databases in use. 
  * [DBMS and Uniface Characteristics](DBMS_and_UNIFACE_characteristics.md)  
Before developing database connectors for Uniface, you need to be familiar with the DBMS and Uniface characteristics that are relevant for the developer of a DBMS connector.
  * [Integrate a User-Defined Database Connector with Uniface](Integrating_the_connector_with_UNIFACE.md)  
Uniface allows you to define up to ten user-defined DBMS connectors, called UD0 through UD9, in every installation of Uniface or the Uniface Application Server. 
  * [Develop a Database Connector Incrementally](Incremental_connector_development.md)  
During connector development, you can integrate an incomplete DBMS connector with Uniface for testing purposes. 

**Related Information**  

[APIs: Database Connector Interface](APIs_DatabaseConnectorInterface.md "The Database Connector Interface is an API for building customized database connectors.")

[Changed Functionality in the Database Connector Interface](ChangedFunctionalityInDCI.md "The Uniface database connector interface is very stable and changes to it are infrequent.")