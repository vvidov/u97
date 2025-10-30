[📋 Table of Contents](../toc.md)

---

# Referential Integrity and Overflow Tables

The relationship between a base table and its overflow table is managed by the Uniface kernel. When describing relationships and foreign key rules to the database connector, the Uniface kernel inserts the appropriate relationships and rules for overflow tables.

As a rule, database connectors do not need to distinguish between base tables and overflow tables. Connectors that do, can determine the nature of the relationship by looking at RelationshipType->IsOverflow. 

**Related Information**  

Referential Integrity Limitations

[Overflow Tables](Overflow_tables.md "Most DBMSs impose upper limits to the number of fields in a table, the length of a field, and the length of a record. Furthermore, some DBMSs do not support variable-length fields with a high maximum length. To overcome these limitations, Uniface can automatically split tables at the model level into two tables at the connector interface levelthe base table and the overflow table.")

RelationshipType