[📋 Table of Contents](../toc.md)

---

# Characteristics

Type of field, which determines Uniface behavior for the field and its contents

Attribute |  Value  
---|---  
Physical Property Name| UFLD_INDB  
Property Type| choice  
Value |  Representation |  Description  
---|---|---  
Y| In Database|  Field contents are stored in the database. The field name is the table column name. If the parent entity is not in a database, this value is the same as Non-Database.  
N| Not in Database|  Field contents are not stored in the database, even if the parent entity is defined as In database. For example, an employee's age could be computed each time an occurrence is retrieved.  ![Caution icon](../images/caution_icon.jpg)Caution: If the entity is used as a parameter, only In Database fields are available for use in the entity parameter.  
B| Boilerplate|  Field contents are not stored in the database and are not repeated in entity occurrences. The field values are retained when the structure editor functions such as ^CLEAR, ^STORE, ^ADD_OCC (or the equivalent Proc statements) are issued for the surrounding entity. Use for buttons and fields containing static data, such as images or labels.   
X| Control|  Same as Boilerplate, but the field cannot have focus in Form components. When selected at runtime, the normal Uniface structure editor checks are not performed. For other component types, Control fields are the same as Boilerplate fields.  For example, by defining the Quit button as a control field, you can leave a component even when some of the fields contain incorrect data. A control field is treated like a boilerplate field.