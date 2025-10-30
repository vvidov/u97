[📋 Table of Contents](../toc.md)

---

# Uniface Repository

The Uniface Repository is an SQL-capable database used to store definitions and properties of development objects, process and organization models, and portals for Uniface applications. 

By default, an SQLite database is installed and configured as the Repository. However, it is possible to use another supported DBMS, Microsoft SQL Server, MySQL, or PostgreSQL. For the supported databases, see the Platform Availability Matrix.

Uniface includes DBMS connectors for all supported databases. After installation, you can configure Uniface to use another supported database. For more information, see [Configuring the Database Connector](Set_the_database_connector_version.md "When Uniface is installed, it is configured to use the default database for the platform. In most cases, you will need to configure Uniface to connect to a different database, or to several databases."). For more information on configuring and using a specific database for the Repository, consult the Uniface Database Connector documentation for your database. 

Definitions in the Repository can be created, viewed, and maintained using the Uniface Development Environment. Each object in the Repository is defined once and used often, which promotes reusability of definitions and the inheritance of properties between parent and child objects. 

**Related Information**  

[Database Connectors](DBMSConnectors.md "To access, retrieve, and store data, Uniface provides database connectors that translate Uniface I/O requests into the target database's data definition and manipulation languages.")