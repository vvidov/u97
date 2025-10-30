[📋 Table of Contents](../toc.md)

---

# Error Triggers in Web Applications

The error triggers in a Web application cannot be fired interactively. They are fired in batch mode during processing of the HTTP request. 

When you modify an occurrence in the browser and resubmit the data to the server, webload and reconnect for DSPs, or webget for USPs, attempt to synchronize the data on the browser with that on the server. They attempt to reconnect each existing occurrence to the database and validate new occurrences. Errors can occur during this process, such as: 

  * Database occurrences are locked when retrieved again from the database (only when using paranoid locking) 

  * Database occurrences are no longer present in the database 

  * Duplicated keys are encountered

  * Exceptional I/O errors 

If such an error is encountered, the On Error triggers are fired after the complete input stream is processed, for each occurrence that could not be connected to the database. (For USPs, if the Webget Synchronization property of the Submit button is cleared, occurrences are not reconnected to the database.)

## Using Error Triggers 

During processing of webload (or webget), Uniface uses a CRC checksum and the locking option to check whether or not the modified data can be stored in the database. If the modified data cannot be stored, Uniface fires the On Error triggers for each modified occurrence. 

If the On Error trigger is empty, Uniface generates a default error message. The way in which this is presented to the user differs between USPs and DSPs. In DSPs, websave generates a JSON stream and the JavaScript displays the message in a pop-up window. In USPs, webgen creates an HTML stream.

You can add code in the On Error triggers to program your own response. 

Suppose multiple users modify an entity simultaneously. In a stateful environment, cautious locking can be used to guarantee the data integrity. In a Web environment, you can only use optimistic locking, so a users modification is ignored if the fields have been modified since the data was last sent to the browser. 

However, if a modification is not accepted, the user needs feedback, as well as the current data to try it again. 

In entity-level On Error trigger, Uniface sets the default error message ($text("%%$error")) to $occproperties(Entity)="errormsg=$text(%%$error), but only if the trigger has been fired due to a validation error for a field or key. 

In the field-level On Error trigger, Uniface sets the default error message to $fieldproperties(Field)="errormsg=$text(%%$error)

## Example: USP Error Processing

This example shows how to use the On Error trigger to give feedback and the new data to the user. MESS is a non-editable field for displaying information on the server page, and SHARED_TABLE is an entity that can be modified by multiple users. In the On Error trigger of entity SHARED_TABLE, add the following Proc code:

    MESS="The data has been modified by someone else. %\
    Please try and submit it again."
    clear/e "SHARED_TABLE"
    retrieve/e "SHARED_TABLE"
    webgen

**Related Information**  

On Error (Entity)

On Error (Field)