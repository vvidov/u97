[📋 Table of Contents](../toc.md)

---

# Locking in Web Applications

Locking in Web applications behaves differently from non-Web applications because fields cannot be locked in a browser. Uniface maintains the data integrity of web applications using a CRC checksum. You can use the On Error triggers to influence the behavior of the application after a data conflict occurs. You can also maintain the integrity using the U_VERSION field.

  * Optimisticoptimistic locking is feasible in Web environment. If multiple users modify the same data simultaneously, the modification made by one user is stored. The On Error triggers are fired for modified occurrences of the other users. 

  * Cautiouscautious locking is not feasible because server pages are stateless. This means that the Web Application Server is unaware of data modifications until the browser submits the modified page to the server. In a Web application, Cautious locking behaves in the same way as an Optimistic locking.

  * No Updatesno updates locking prevents data from being updated. Users can modify data in the browser but the data is not stored in the database. When Uniface handles a request and finds that data is modified, it ignores the modification and fires the On Error trigger for the modified occurrences. If the Locking property of an entity is set to No Update, Uniface does not generate a CRC checksum . You can set the syntax of all its fields to not editable (NED) to prevent users from editing the fields in browsers. 

  * Paranoidif you want to use paranoid locking, you must ensure rollback and commit follow each transaction to release locks and commit the data. You can code this in the Set State trigger. 

**Subtopics**

  * Using a U_VERSION Field in a Server Page  
Data integrity can be maintained using the U_VERSION field in a Web application. You can copy the U_VERSION field to a hidden non-database field that is sent to the browser. When handling a request, compare the hidden field with the U_VERSION to decide if the modified data can be written to the database.

**Related Information**  

[Error Triggers in Web Applications](Error_Triggers.md "The error triggers in a Web application cannot be fired interactively. They are fired in batch mode during processing of the HTTP request.")

Using a U_VERSION Field in a Server Page

On Error (Entity)

On Error (Field)