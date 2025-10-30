[📋 Table of Contents](../toc.md)

---

# Modifying the Application Model

Modify the application model to ensure that data access, locking, syntax checking, and validation is compatible with the Web application.

  * If you use paranoid locking, ensure rollback and commit follow each transaction to release locks and commit the data. 

Fields cannot be locked in a browser, so cautious locking is inapplicable. For more information, see [Locking in Web Applications](Locking_1.md "Locking in Web applications behaves differently from non-Web applications because fields cannot be locked in a browser. Uniface maintains the data integrity of web applications using a CRC checksum. You can use the On Error triggers to influence the behavior of the application after a data conflict occurs. You can also maintain the integrity using the U_VERSION field.").

  * To send feedback to the browser if field validation fails, use the On Error triggers.

For more information, see [Error Triggers in Web Applications](Error_Triggers.md "The error triggers in a Web application cannot be fired interactively. They are fired in batch mode during processing of the HTTP request.").

  * Choose the default widgets for dynamic and static server pages.

Many form widgets have no equivalent server page widget. This is especially true for static server pages. If there is no equivalent, you can choose the RawHTML widget and, after the field is drawn in a server page, implement the graphic appearance using other tools such as HTML or JavaScript.

  * Review the Proc code in triggers that are unavailable in Web applications (see Triggers in Static Server Pages). 

In server page components that use the application model, you may need to drop functionality or implement it using another method.

**Related Information**  

Widget Equivalents

Creating the User Interface