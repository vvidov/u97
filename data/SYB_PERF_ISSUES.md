[📋 Table of Contents](../toc.md)

---

# Sybase Performance Considerations

You can use Sybase stored procedures and user options to improve the performance of your application. 

Uniface implements the following features to improve performance: 

  * Fields that are not painted on the Uniface form and are not explicitly mentioned in Proc code, are not selected, fetched, inserted, or updated by the DBMS connector. 

  * Sybase does not allow NULL bit fields. Therefore, the SYB connector converts any request to store a NULL bit field to store a 0 (FALSE), so the field is skipped. 

  * The connector supports the Uniface stepped hitlist mechanism with a default step size of 10 by using Sybase cursors. 

![Note icon](../images/note_icon.gif)Note: Sybase cursors may result in poor performance if multiple sessions have to manage multiple cursors. An alternative is to use the same select  option to disable the use of cursors for hit list management. For more information, see [Same-Select Mechanism for Hitlist Management](SYB_LIMITS_5BE4418EAFB4402CF66EA1DC16D78252.html#concept_5BE4418EAFB4402CF66EA1DC16D78252__section_C7C7F204E29748409974588776EB85B0).

  * The SYB connector can work with a database that has been configured for chained transactions. For more information, see [Transaction Control on Sybase](SYB_COMMIT_ROLLBACK_CONSID.md "Both commit and rollback instruction are fully supported by Sybase.").

In addition, you can make use of the following options to influence the performance of your application: 

  * To limit the number of returned hits, you can use maxhits parameter with the Proc read statement. You can also configure the step size using the step parameter. 

  * Use Sybase stored procedures. For more information, see Sybase Stored Procedures. 

  * Use the [disable proc check](disable_proc_check.md "Disable the Sybase connector check for stored procedures.") option, if possible. 

  * Use the [step size](step_size_1.md "Set the size of each step in the Uniface stepped hitlist.") option to configure the size of each step in the hitlist. 

  * Use the tds_packetsize option to control the size of data packets

**Subtopics**

  * [Sybase Configuration Parameters](SYB_Configuration_parameters.md)  

**Related Information**  

[read](read_1.md "Fetch an occurrence of the hitlist.")