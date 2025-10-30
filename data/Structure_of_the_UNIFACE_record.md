[📋 Table of Contents](../toc.md)

---

# Structure of the Uniface Record

Uniface distinguishes between the fixed part and the variable part of the record.

The fixed part consists of fields which are a one-to-one representation of fields at the model level. The variable part consists of one field (possibly continued in overflow records) that contains one or more fields at the model level. The contents of the variable part are automatically handled by Uniface. 

With the exception of segmented fields for handling large amounts of data, such as BLOBs, the connector does not need to know about this record structure. 

## Variable-Length Packing Codes

Fields in the fixed part of the record are treated as fixed-length fields by Uniface internally, although they may be variable-length fields in the database. Uniface provides special model-level packing codes (VC1 through VCn, VU1 through VUn and VR1 through VRn) to indicate a field in the fixed part of the record which must be stored as a variable-length field in the database when possible. 

Uniface automatically translates these packing codes to the connector-level packing code pC, pU or pR, with the following descriptions governing the characteristics of the field: 

  * The field ufmax in the field list is set to the maximum length 

  * The variable-length property (mask value 4) is set in the field ufbits in the field list 

Uniface automatically handles trailing spaces with variable-length fields in the fixed part of the record. 

**Subtopics**

  * [Overflow Tables](Overflow_tables.md)  
Most DBMSs impose upper limits to the number of fields in a table, the length of a field, and the length of a record. Furthermore, some DBMSs do not support variable-length fields with a high maximum length. To overcome these limitations, Uniface can automatically split tables at the model level into two tables at the connector interface levelthe base table and the overflow table. 
  * [Segmented Fields](Segmented_fields.md)  
Some databases support special storage formats, such as BLOBs, for fields that can be very long. This storage format allows the record to contain a pointer or reference to the data instead of the data itself. The field data can be retrieved or stored in multiple segments using special functions available in the API. Uniface uses the generic term _segmented field_ for this storage format. 

**Related Information**  

Variable-Length Packing Codes