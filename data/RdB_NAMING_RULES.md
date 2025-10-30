[📋 Table of Contents](../toc.md)

---

# Naming Rules on Rdb

## Field Names

  * Field names may be up to 31 characters long and may contain letters, numbers, dollar signs ($) and underscores (_). 

  * The first character of a field name must be a letter. 

  * The last character of a field name must not be either a dollar sign or an underscore. 

  * If a field name exceeds 31 characters, the name is truncated to 31 characters.

  * If the field name ends with a dollar sign or underscore, the name is truncated at the last character preceding the dollar sign or underscore. 

## Database Names

The maximum length of a database name is 39 characters.