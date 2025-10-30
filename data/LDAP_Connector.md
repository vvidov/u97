[📋 Table of Contents](../toc.md)

---

# LDAP Connector

The Uniface LDAP connector enables you to connect with LDAP servers, including stand-alone LDAP servers and X.500 Directory System Agents with an LDAP gateway installed. 

Reading, writing and searching actions are fully supported, within the limitations of the LDAP protocol.

The connection is established using information stored in the .asn file. Authentication details (user name and password) can also be located in the .asn file. 

Once the connection has been established, the following actions are possible: 

  * Perform LDAP operations and obtain results

  * Create, update or delete entries in the LDAP database

  * Read or search based on input parameters

  * Close the connection

Connector  |  Description  
---|---  
Mnemonic |  LDP  
Supported version | 

  * LDP 1.0 for Windows 32-bit and most Unix platforms
  * LDP 2.0 for Native LDAP on Windows 32- and 64-bit systems, Linux, and Unix platforms

The LDAP connector uses the LDAP V3 protocol. For the supported platforms and product versions, see the Platform Availability Matrix.  
Unicode support |  The complete Unicode range is supported on both Windows and Unix. The LDP 2 0 connector uses Unicode exclusively, independent of $DEF_CHARSET.  
  
## Requirements for LDP 2.0 on Linux

On Linux, the LDP 2.0 connector requires the RPM package openldap-2.2.13-7.4E to be installed, because the connector depends on the shared object libldap-2.2.so.7, which is provided by this package.

**Subtopics**

  * LDAP  
The Lightweight Directory Access Protocol (LDAP) is a protocol for accessing online directory services. It offers common access to a centralized facility for storing and maintaining user access privilege, email, and sign-on information which can be shared among Web servers, mail servers, news servers and Uniface applications. 
  * [LDAP Connector Options](LDAPConnectorOptions.md)  
You can assign LDAP connector options using the USYS$LDP_PARAMS setting in the [DRIVER_SETTINGS] section of the assignment file.
  * [Database Access on LDAP](LDAPLogonPath.md)  

  * LDAP Data Structure  
LDAP data is stored in a record-like structure, called an _entry_. No table or field definition information is stored in the LDAP environment. Instead, each entry contains its own field definitions. 
  * Data Storage and Retrieval on LDAP  
LDAP differs substantially in structure from traditional relational databases.
  * Map LDAP Entries to Uniface Entities  
You cannot use the database import facility with LDAP, so you must manually define a model that maps LDAP entries to Uniface entities. 
  * [Configure Uniface for LDAP](Configure_UNIFACE_for_LDAP.md)  
To configure Uniface to connect to with LDAP, you need to edit the Uniface application assignment file.