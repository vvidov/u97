[📋 Table of Contents](../toc.md)

---

# Using a U_VERSION Field in a Server Page

Data integrity can be maintained using the U_VERSION field in a Web application. You can copy the U_VERSION field to a hidden non-database field that is sent to the browser. When handling a request, compare the hidden field with the U_VERSION to decide if the modified data can be written to the database.

The following is an example of using U_VERSION to maintain the integrity of entity TIMESHEET.

  1. In the entity TIMESHEET, define a database field U_VERSION whose data type is String with packing code C1.

  2. In the entity TIMESHEET, define a non-database field DUMMY whose data type is String with packing code C1 and with syntax HID.

  3. Define a server page TEST_UVERSION.

  4. Load fields of TIMESHEET in TEST_UVERSION except the U_VERSION field.

  5. In TEST_UVERSION, add a button (SAVE) for submitting a request from a browser to the server for saving the modified occurrences.

  6. In the Operation trigger of TIMESHEET, define an operation:
         
         Operation carry_on
            Webget
            Webgen
         end

  7. Set the Activation URL property of TIMESHEET as: TIMESHEET.carry_on. 

  8. In the Local Proc trigger, define an entry:
         
         entry save_u_version
            clear/e "TIMESHEET"
            retrieve/e "TIMESHEET"
            $1=1
            while($1-1 < $hits("TIMESHEET")) 
              setocc "TIMESHET", 
              $1 DUMMY=U_VERSION 
              $1 = $1+1
            endwhile
         end

  9. In the Execute trigger of TIMESHEET, add:
         
         call save_u_version
         webgen

  10. In the Details trigger of button SAVE, add: 
         
         store/e "TIMESHEET"
         call save_u_version

  11. In the Write trigger of entity TIMESHEET, add: 
         
         if (DUMMY = U_VERSION)    
            write
         endif

**Related Information**  

[U_VERSION for Improving Locking Performance](Improving_locking_performance_with_U_VERSION.md "Uniface supports a version mechanism which can improve performance by using a field called U_VERSION. U_VERSION is a one-byte field which you must assign to an entity for it to work. In other words, it is not automatically available.")