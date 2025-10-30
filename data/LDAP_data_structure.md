[📋 Table of Contents](../toc.md)

---

# LDAP Data Structure

LDAP data is stored in a record-like structure, called an _entry_. No table or field definition information is stored in the LDAP environment. Instead, each entry contains its own field definitions. 

All LDAP entries contain at least one _object class_ field. Object classes are defined on the LDAP server as a set of mandatory and optional fields. 

## Field Types

Object class definitions also specify the data type of each field. LDAP recognizes the following field types: 

  * Single-value string fields (fixed length) 

  * Multiple-value string fields (values are separated by a newline character) 

  * Binary data fields 

## Tree Structure

LDAP organizes data into a hierarchical tree structure where each node in the tree represents an entry in a database. Entries correspond to a real-world object, that is, a person, department, organization, or country. They are collections of attribute-value pairs and are identified unambiguously by a _distinguished name_. A distinguished name is a combination of the entry name and the names of its parent entries, and is unique for all entries in a database. Typical attributes include the following: 

  * oorganization 

  * ouorganizational unit 

  * ccountry 

  * givennamegiven name 

  * cncommon name 

  * emailemail address 

  * telephonenumbertelephone number

**Related Information**  

LDAP

Data Storage and Retrieval on LDAP