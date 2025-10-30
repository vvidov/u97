[📋 Table of Contents](../toc.md)

---

# Develop a Database Connector Incrementally

During connector development, you can integrate an incomplete DBMS connector with Uniface for testing purposes. 

![Note icon](../images/note_icon.gif)Note: Uniface does not guarantee the correct operation of products integrated with an incomplete DBMS connector. 

To develop a connector incrementally: 

  1. Run the Uniface installation program in the Uniface installation directory and select the user-defined connector. For more information, see the relevant information for your connector guide. 

  2. In the Uniface Development Environment, develop a test application with an entity in the database for which you are developing the connector. 

  3. Implement the Info('I'), Message ('M'), and Logon ('L') connector requests. For more information, see Info('I'), Message ('M'), and Logon ('L').

  4. Define a connector error code for every connector function that is not implemented, as follows: 

     1. Set uctrl->udrverr to the connector error code. 

     2. Return to Uniface with the return value for Exceptional error.

  5. Compile the incomplete connector. 

  6. Run the test application with the /pri command line setting set to 255. 

  7. Attempt to enter, store, modify and retrieve data. For more information, see I/O Message Levels.

  8. Observe the error messages in the message frame. If an error message appears for a connector request that is not implemented, the integration of the connector has been successful. 

  9. After running the test application, implement the first connector function that returned an exceptional error. 

  10. Compile the connector. 

  11. Repeat this procedure from the step 6, continuing the loop until you have successfully implemented all connector requests. 

**Related Information**  

Integrate a User-Defined Database Connector with Uniface