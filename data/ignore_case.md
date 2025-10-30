[📋 Table of Contents](../toc.md)

---

# ignore case

Search ignoring case. 

USYS$RDB_PARAMS = ignore case

USYS$RDB_PARAMS = K

## Use

The case sensitive (L) and ignore case (K) connector options are mutually exclusive. 

## Description

When the connector instructs Rdb to perform an indexed search, it uses a select statement that contains the starting with predicate (in the where part of the statement). The value following the starting with predicate is case sensitive. 

In some situations a non-case sensitive search may be required when a retrieve profile is entered.You can use K or ignore case search connector option to switch off case sensitivity. This causes the connector to generate SQL statements containing a like predicate together with the ignore case clause, instead of the starting with predicate. Rdb then performs a table-scan (instead of an indexed search). 

Although case-sensitive searches occur by default, the L or case sensitive connector option is provided so that you can set the overall search strategy to K, and override this locally using the L connector option where necessary. 

**Related Information**  

[case sensitive](case_sensitive.md "Search case-sensitive \(default\).")