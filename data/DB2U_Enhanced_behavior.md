[📋 Table of Contents](../toc.md)

---

# Field Subsetting in DB2

Fields that are not painted on the Uniface form and are not explicitly mentioned in Proc code, are not selected, fetched, inserted, or updated by the DBMS connector. The Uniface kernel determines which fields are required (or not) depending on the Field List property of the component entity.

![Note icon](../images/note_icon.gif)Note: The older DB2 U2.1 connector did not support this feature, so all fields in component entities were always retrieved. To force your application to retrieve all fields of a component entity when using the DB2 U3.x or U4.x connector, you must change the Field List property to All fields.

**Related Information**  

Field Lists

Field List