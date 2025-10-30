[📋 Table of Contents](../toc.md)

---

# Installation and Configuration Considerations for solidDB

## Network Considerations

Both the Uniface Application Server and solidDB network capabilities can be used. The Uniface Server connects Uniface to the connector, and the solidDB network capabilities are used to communicate between the connector and the solidDB database. 

## Permissions

For each database that a user accesses, the user must have select permission on certain system tables. The solidDB installation program sets up permissions so that all users can read the necessary system tables by default. However, database owners can control the permissions on the system tables in their own databases. For permissions on tables and databases, consult your solidDB documentation .