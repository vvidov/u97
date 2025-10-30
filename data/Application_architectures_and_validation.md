[📋 Table of Contents](../toc.md)

---

# Application Architectures and Validation

The validation strategy selected often depends on the application architecture. 

When implementing validation in an application, the following issues must be considered: 

  * The processing and database I/O overhead associated with validation. 

  * Centralization of validation logic in the application, for either performance or maintenance reasons. 

  * The flexibility of the validation mechanism. Can it respond to changing business rules? 

  * Some validation procedures require direct access to stored data. There may be design or security considerations preventing or discouraging this access. 

**Subtopics**

  * Validation in Client/Server Applications  
In client/server applications, most of the application processing occurs in the client machines, with a central database located on a server. 
  * Validation in Multi-Tier Applications  
In multi-tier applications, validation is typically centralized in a business logic layer.
  * Validation in OLTP Applications  
In an online transaction processing (OLTP) application, all validation occurs on the server in batch mode.

**Related Information**  

Validation in Web Applications