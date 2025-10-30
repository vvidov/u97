[📋 Table of Contents](../toc.md)

---

# Define the Fields of the ORDERLINE Entity 

In this step, we complete the field definitions for the ORDERLINE entity. 

## Before You Begin

Create the SALES application model and its entities. For more information, see [Create the SALES Application Model and Entities](tutorialCreateModelAndEntities.md "In this step, we create an application model object called SALES and two modeled entitiesORDERS and ORDERLINES.").

  1. In the Model Editor, select the ORDERLINE entity and click Entities. 

  2. Create an ORDERLINE_NUM field, and set the following properties:

Property  |  Value |  Remarks  
---|---|---  
Name |  ORDERLINE_NUM |  Field name  
Description |  Line number |  Optional field description   
Data Type |  Numeric |  Numeric data type   
Database Interface |  C9 |  Field length is set to 9 characters  
Label |  Nr |  Default field label used in user interface components  
  
  3. Add a field called ORDERNUM and change the following properties:

![Note icon](../images/note_icon.gif)Note: The ORDERLINE entity will have a relationships with the ORDERS entity. To implement the relationship, it must have a field to hold the foreign key. 

Property  |  Value |  Remarks  
---|---|---  
Name |  ORDERNUM |  Field name  
Description |  Primary key + OrderFK |  Optional field description indicates that this field is intended as part of the primary key, and will also hold the ID of the ORDER entity.  
Data Type |  Number |    
Database Interface |  C16 |  Field length is set to 16 characters  
  
  4. Create a field called ARTICLE. 

Property  |  Value |  Remarks  
---|---|---  
Name |  ARTICLE |  Field name  
Description |  Article |  Optional field description   
Label |  Article |  Label used in user interface components  
Data Type |  String |    
Database Interface |  W100 |  Field length is set to 100 Unicode characters  
Field Syntax |  MUL |  Unicode allowed  
  
  5. Create a field called QUANTITY and change the following properties:

Property  |  Value |  Remarks  
---|---|---  
Name |  QUANTITY |  Field name  
Description |  Quantity |  Optional field description   
Label |  Quantity |  Label used in user interface components  
Data Type |  Numeric |    
Database Interface |  N20 |  Numeric packing code, 20 digits  
  
  6. Create a field called UNIT_PRICE with the following properties:

Property  |  Value |  Remarks  
---|---|---  
Name |  UNIT_PRICE |  Field name  
Description |  Unit Price |  Optional field description   
Label |  Price |  Label used in user interface components  
Data Type |  Numeric |  Numeric data type  
Database Interface |  M1.2 |  Packing code for Money, to 2 decimal points   
Field Syntax |  MAN |  Mandatory  
  
  7. Create a field called LINE_TOTAL with the following properties:

Property  |  Value |  Remarks  
---|---|---  
Name |  LINE_TOTAL |  Field name  
Description |  OrderLine total |  Optional field description   
Label |  Line Total |  Label used in user interface components  
Data Type |  Numeric |  Numeric data type  
Database Interface |  M1.2 |  Packing code for Money, to 2 decimal points   
Comments |  Quantity * Unit Price at time of order |  Add longer remarks and object documentation.  
Widget Type: Form / Report |  NoEditBox |  This field is calculated, not entered by the user so make it display only.  
Widget Type: Dynamic Server Page |  StaticText |    
Widget Type: Static Server Page |  Text |    
  
Figure 1. Fields of Entity ORDERLINE  
![Fields of ORDERLINE.SALES entity](../images/defineFieldsORDERLINE.png)

  8. Click OK to return to the Define Entity form.

**Related Information**  

[Fields](fields.md "Fields belong to entities and represent the columns of a database table. The field definitions enable you to define properties such as the data type and field length. In addition, you can define non-database requirements, such as the default user interface.")

Widgets