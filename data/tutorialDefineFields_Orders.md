[📋 Table of Contents](../toc.md)

---

# Define the Fields of the ORDERS Entity

In this step, we will define the fields of the ORDERS entity. 

## Before You Begin

Create the SALES application model and its entities. For more information, see [Create the SALES Application Model and Entities](tutorialCreateModelAndEntities.md "In this step, we create an application model object called SALES and two modeled entitiesORDERS and ORDERLINES.").

The order of the fields in the entity is the order of the columns in the database table. In general, fields that can be used as primary keys should be first, followed by most frequently-used fields with a fixed length. Variable-length fields (such as those containing documents or images), should be last.

  1. Define an ORDERNUM field in the ORDERS entity.

     1. With ORDERS selected, click the Fields button to display the Define Field form.

     2. To create a new field, click New and enter the name ORDERNUM. 

     3. Enter a Description and a Label. 

Labels are UI elements that should provide a concise description of the associated field on any UI component. 

     4. Edit other field properties in the Details section of the form:

        * Characteristicsdetermines Uniface behavior for the field and its contents. If set to a value other than Database, the field is not used for database I/O. 

        * Data Typespecifies the Uniface data type of the field, which determines how Uniface handles the data during processing and storage. For a database field, it is used to determine the data type of the associated table column. 

        * Interfacespecifies the mapping between the Uniface data type and the database data type (known as the storage format). This mapping is known as a packing code. It may be entered directly as a shorthand code or it can use an inheritable template. 

![Tip icon](../images/tip_icon.jpg)Tip: By defining templates for frequently used interface, syntax, and layout formats, you can speed up development and ensure consistency. For now, we will use shorthand codes. choose Shorthand, before entering the shorthand code.

        * Widget Typespecifies the default user interface control used on presentation components. 

Table 1. Properties of Field ORDERNUM Property  |  Value |  Remarks  
---|---|---  
Name |  ORDERNUM |  Field name  
Description |  Order Number |  Optional field description   
Label |  Order Number |  Default field label used in user interface components  
Data Type |  Numeric |  Numeric data type   
Database Interface |  C16 |  Field length is set to 16 Unicode characters  
  
  2. Create a DATE field to hold the order date, and set its properties as follows: 

Property  |  Value |  Remarks  
---|---|---  
Name |  DATE |  Field name  
Description |  Order Date |  Optional field description   
Label Text |  Date |  Field label used in user interface components  
Data Type |  Date |   
Database Interface |  D |  Date packing code (automatically defined by template)  
Field Syntax |  MAN |  Mandatory field  
Field Layout |  DIS(dd Mmm* yyyy) |  Date will be displayed using the specified format; for example 28 December 2015  
  
  3. Create a field called CUSTOMER, and set its properties as follows: 

Property  |  Value |  Remarks  
---|---|---  
Name |  CUSTOMER |  Field name  
Description |  Customer |  Optional field description   
Label Text |  Customer |  Default field label used in user interface components  
Data Type |  String |    
Database Interface |  W60 |  60 Unicode characters  
Field Syntax |  MAN, MUL |  Mandatory field, supports Unicode characters  
  
  4. Create a field called STATUS field to hold the order status. 

This field will have a limited number of values, so we will define the default widget to use in presentation components.

Property  |  Value |  Remarks  
---|---|---  
Name |  STATUS |  Field name  
Description |  Order Status |  Optional field description   
Label Text |  Order Status |  Field label used in user interface components  
Database Interface |  C1 |  Field length is set to 1 single-byte character. The value can be mapped to a representation in the ValRep property.  
Widget Type: Form / Report |  DropDownList |  There are only a limited number of supported status values. These are best presented in a drop-down list.  
Widget Type: Dynamic Server Page |  DropDownList  
Widget Type: Static Server Page |  Menu  
Value and Representation |  P=Pending authorization  
A=Awaiting stock  
D=Dispatched |  Define the values and they way they are represented in the user interface.  
  
  5. Define the possible values of the STATUS field.

The STATUS field can contain a limited number of possible values, which can be displayed in a list. You can define the values and their UI representation, and the initial value, in the widget properties.

     1. Select the STATUS field, and click the `[>>]` button next to one of the Widget Types, such as Form / Report.

     2. Set the values and representations as shown.

![ValRep list for STATUS field](../images/setStatusValRep.png)

![Note icon](../images/note_icon.gif)Note: This is known as a ValRep list. It is an associative list in which each list item consists of two parts in the format Value=Representation. All such lists can be manipulated in Proc. For more information, see [Associative Lists](associativeLists.md "Each item in an associative list consists of a pair of associated values separated by an equal sign \(=\), such as a property and its value, or a value and its representation.").

The value will be stored in the database, the representation will be displayed in the user interface. 

The ValRep list is valid for all widgets and does not need to be defined separately for each widget. To confirm this, click the `[>>]` button beside the Dynamic Server Page and Static Server Page widget types. These same list is visible for these widgets.

  6. Create a field called SHIPTO to store the delivery address for the order:

Property  |  Value |  Remarks  
---|---|---  
Name |  SHIPTO |  Field name  
Description |  Delivery address |  Optional field description   
Label Text |  Ship to |  Field label used in user interface components  
Data Type |  String |    
Database Interface |  W100 |  Packing code string data, 100 Unicode characters  
Field Syntax |  MUL |  Allow Unicode characters  
Multiline |  true |  This is a long field (100 characters) and the data is typically displayed over multiple lines, so the widgets should be able to support this. The TextArea widgets used in server pages do this automatically, but the Edit Box widget used in forms must have a property set.  
  
To set the Multiline widget property for the SHIP_TO EditBox widget.

     1. Select the SHIP_TO field, and click the >> button beside the Form /Report Widget Type.

     2. Select the Multiline checkbox. 

![Widget Properties of SHIP_TO field](../images/defineShiptoMultline.png)

Most of the widget properties are tri-state check boxes. When the value is undefined, the value used is the default, or the value as defined in the application .ini file. Selecting the Multiline property turns this widget into a Multi-line Edit Box. 

  7. Create a TOTAL field to hold the total value of the order. Because this value can be calculated from order lines, we will define it as a non-database field. 

Property  |  Value |  Remarks  
---|---|---  
Name |  TOTAL |  Field name  
Description |  Order total |  Optional field description   
Label Text |  Total |  Label used in user interface components  
Data Type |  Numeric |   
Database Interface |  M1.2 |  Packing code for Money, to 2 decimal points   
Widget Type: Form / Report |  NoEditBox |  This field is calculated, not entered by the user so make it display only.  
Widget Type: Dynamic Server Page |  StaticText  
Widget Type: Static Server Page |  Text  
  
![Properties of TOTAL field of ORDERS.SALES entity](../images/defineFieldTotal.png)

  8. Click OK to return to the Define Entity form.

**Related Information**  

[Fields](fields.md "Fields belong to entities and represent the columns of a database table. The field definitions enable you to define properties such as the data type and field length. In addition, you can define non-database requirements, such as the default user interface.")

Widgets

ValRep Lists for Widgets