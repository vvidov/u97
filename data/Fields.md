[📋 Table of Contents](../toc.md)

---

# Fields 

Fields belong to entities and represent the columns of a database table. The field definitions enable you to define properties such as the data type and field length. In addition, you can define non-database requirements, such as the default user interface. 

The following field properties determine how data is stored, entered, and displayed:

  * _Field interface_ format in which data is stored in the database.

Uniface uses _packing codes_ to map Uniface data types to DBMS storage formats. Each data type supports a set of different packing codes. Field interface definitions range from simple requests to use DBMS defaults, to complex definitions for variable-length techniques and subfields.

  * _Field syntax_ syntax as entered by the user. For example, a date must be entered as DD-MMM-YYYY, or a text string must be all uppercase. Syntax definitions can convert string data to uppercase, delete trailing spaces, prevent the user editing data, allow digits only, and so on. 

  * _Field layout_ display format. For example, a numeric field is displayed as euros with 2 decimal places. The layout definition has no connection with how data is stored in the database. Formatting occurs after data has been retrieved. The layout of the day, month and year in a date field can be displayed in different formats, such as: TUE-18-JUL-1974, 18/07/74, 18-JUL-74. 

  * _Widgets_ user interface on a form, report, or server page. Widgets display data values and control how these are modified. 

You can define and apply templates for the field interface, syntax, and layout. Fields inherit the definitions from the templates, so if you make a change in the template they are propagated to fields that use the template. This can enforce consistency and speed development. 

You can define rules for event processing, such as what to do when a field value is changed, in field-level triggers. When a user enters or changes data in a field, Uniface checks that the data conforms to what is allowed for the data type of that field, and checks for syntax as defined in a field syntax definition. Fields are automatically validated if the field has been modified or the field has not yet been validated successfully. 

**Subtopics**

  * [Defining Modeled Fields](Define_a_field_within_an_application_model.md)  
Fields belong to entities, so an entity must be defined before you can define its fields.
  * [Field Interfaces](fieldInterfaces.md)  
A field interface defines the physical storage format of the field in the database. Field interface definitions can consist of simple requests to use DBMS defaults, or they may be complex definitions for variable-length techniques, subfields, and so on. 
  * [Field Layout](fieldLayout.md)  
Field layout specifies how Uniface formats the data in a field for display. For example, the layout of the day, month, and year in a date field can be displayed in different formats, such as: TUE-18-JUL-1974, 18/07/74, 18-JUL-74.
  * Field Syntax  
Field syntax defines the input format for data, including the entry format (for example, 1-Dec-05 or 20051201), the allowed characters, and whether fields are mandatory or read-only. 
  * Variable-Length Fields  
Variable-length fields store only the actual data in the field, and not the trailing spaces that would be added for a fixed-length field. 

**Related Information**  

Packing Codes

Widgets