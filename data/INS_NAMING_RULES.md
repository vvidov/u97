[📋 Table of Contents](../toc.md)

---

#  Naming Rules for Ingres

## Table Names

You can use letters, numbers, underscores (_), dollar symbols ($), hash symbols (#), and at symbols (@) in table names in Ingres. However, you must comply with Uniface naming conventions. Uniface entity names can only contain letters, numbers, and underscores (_), and they must begin with a letter. You cannot name a table that begins with ii. 

The maximum length for a table name is 32 characters, but you are advised to restrict table names to 28 characters because Uniface appends the table name with a suffix when naming indexes and constraints. 

## Field Names

You can use letters, numbers, underscores (_), dollar symbols ($), hash symbols (#), and at symbols (@) in field names in Ingres. However, you must comply with Uniface naming conventions, and Uniface field names can only contain letters, numbers, and underscores (_), and they must begin with a letter. 

The maximum length for a field name is 32 characters. 

You are not allowed to use any of the Ingres reserved words for the names of entities or fields. These reserved words are listed in the Ingres documentation. 

## Relationship Names

You can use letters, numbers, underscores (_), dollar symbols ($), hash symbols (#) and at symbols (@) in relationship names in Ingres. However, you must comply with Uniface naming conventions, and Uniface relationship names can only contain letters, numbers, and underscores (_), and they must begin with a letter. 

The maximum length is 32 characters, but you are advised to restrict relationship names to 28 characters, because Uniface appends the relationship name with a suffix when naming constraints.