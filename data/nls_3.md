[📋 Table of Contents](../toc.md)

---

# nls

Enable multibyte character sets. 

USYS$MSS_PARAMS = nls : on | off

## Description

When set on, multibyte character sets are supported, so the connector will remap Char, Varchar, and Text storage formats to Nchar, Nvarchar, and Ntext respectively. Therefore, the number of bytes assigned to the remapped data type is halved, because a single NLS character requires two bytes, while a non-NLS character requires one byte. 

When the nls option is on, DBMS wildcard literals are not supported. This option has no effect on Uniface wildcards. 

For more information, refer to the Microsoft SQL Server documentation. 

## Wildcard Literal Support

DBMS wildcard literal support means that if a DBMS wildcard is included in the actual data, it is escaped out so that the DBMS does not treat it as a wildcard. For example, if the actual data includes a percent sign (%), the % in the data is escaped out and treated as a percent sign and not as a wildcard by the DBMS. 

The difference between a DBMS wildcard literal and a Uniface wildcard is that a Uniface wildcard is translated into the DBMS wildcard. 

**Related Information**  

[Data Packing for Microsoft SQL Server](MSS_DATA_TYPES.md "Uniface packing codes are mapped to MS SQL storage formats \(data types\).")