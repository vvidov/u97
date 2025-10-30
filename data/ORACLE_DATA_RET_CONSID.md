[📋 Table of Contents](../toc.md)

---

# Data Retrieval on Oracle

The read and selectdb Proc statements are supported, with some restrictions.

## read

The following clauses of the read Proc statement are supported, with the indicated restrictions:

  * offset optionenables Oracle's data pagination functionality to be used instead of the Uniface hitlist mechanism. This is supported only by the ORA U7.0 connector or higher.

  * whereall text between the double quotation marks ("") is inserted literally as entered. For example, read where "EMPNO > 10" results in the where clause: 
        
        WHERE (EMPNO > 10) AND (...)

Because the text is inserted literally as entered, values must be entered in a format acceptable to Oracle, taking National Language Support rules into account. 

  * order bysupported using both ascending and descending order, but cannot be applied to Long, Long Raw, BLOB, and CLOB fields. Sorting is always performed by Oracle. 

  * u_wherecannot be applied to Long, Long Raw, BLOB, and CLOB fields in Oracle. 

The offset option to support native data paging is also supported.

## selectdb

The selectdb Proc statement is supported but cannot be applied to Long and Long Raw fields in Oracle. 

## Retrieve Profiles

Uniface uses the ESCAPE clause with the LIKE operator to prevent Oracle wildcard characters in Uniface retrieve profiles from being interpreted. The backslash character (\\) is used as the escape character. Some examples of Uniface retrieve profiles and their corresponding Oracle LIKE profile are shown in the table: 

Table 1. Uniface to Oracle Retrieve Profile Mpaaings Uniface Retrieve profile  |  Oracle LIKE Profile   
---|---  
c_c GOLD *  |  c\\_c%   
c\\_c GOLD *  |  c\\\\\\_c%   
c% GOLD *c  |  c\%%c   
  
Retrieve profiles on character string fields behave differently on fields with the Char storage format than on fields with the Varchar2 storage format. For example, when the value Uniface is stored in a Char(10) and a Varchar2(10) field, respectively, the value matches the profile GOLD *FACE on the Varchar2 field, but not on the Char field. The reason for this is that the Char field stores trailing spaces, and contains 'Uniface' (three trailing spaces). The profile UNI GOLD * matches on both fields. 

As a general rule, retrieve profiles on fixed-length Char fields only give the expected result if the last non-blank character is the GOLD * profile character, or if there is no GOLD * profile character in the retrieve profile. 

Retrieve profiles can contain a maximum number of 400 operators. If a where clause exceeds this limit, error -88 Invalid WHERE clause expression requested is raised. 

**Subtopics**

  * SQL Support on Oracle  
Both the sql Proc statement and the SQL Editor are supported.
  * Oracle Stored Packages  
Uniface generates stored packages containing procedures for most basic I/O operations. 
  * Upgrade Stored Packages  

  * Implementation of Relationships in Oracle  
When the foreign key rule of a relationship is RES or CAS, the relationship is implemented in Oracle by a declarative integrity constraint.The constraint name is the relationship name assigned in the Create Script utility. 

**Related Information**  

[Data Retrieval](DBMS_driver_logic_when_retrieving.md "Every DBMS connector recognizes the same set of connector I/O requests. When retrieving data from the database, Uniface selects the required data with the Select connector request, and fetches it into the component with the Fetch connector request. Uniface uses the Select request to create a partially built hitlist called a stepped hitlist.")

[Data Retrieval Support](DataRetrievalSupport.md "In response to read and selectdb Proc instructions, Uniface issues connector requests to select data into a hitlist and fetch it into the calling component. Special considerations and restrictions may apply for some databases.")

[Data Paging in Web Applications](DataPaging.md "Data paging is a mechanism for grouping records retrieved from a database into discrete chunks \(data pages\), each one displaying a limited number of records. It limits the number of records fetched from the database, even when a large number of records match the query, thereby providing better performance.")

read

u_where

selectdb