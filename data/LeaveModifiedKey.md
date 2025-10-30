[📋 Table of Contents](../toc.md)

---

# Leave Modified Key

Location for handling the processing that should occur after a key (especially a compound key) of an occurrence is modified.

Characteristic |  Description  
---|---  
Trigger abbreviation|  LMK  
Default Proc|  udefault.xml The default Proc code provided by Uniface for this trigger executes the Proc statement retrieve/o to see if an occurrence already exists with this primary key either in the form or in the database.   
Default action|  If no Proc code is present in this trigger, there is no action.   
Return values|  If $status is less than zero, the user cannot leave the current primary or candidate key field.  When the user tries to leave the key field, the rescheduling of the Leave Modified Key is based on the previous result of the retrieve/o statement in the trigger. If retrieve/o returned a non-negative value, even if the return value in $status was less than 0 and the user could not leave the key field, the trigger will not be activated again.   
  
## Trigger Activation

Preconditions: |  The trigger is activated if all the following conditions are met: 

  * The Validate Field and Leave Field triggers for the current field completed successfully (did not return a negative value). 
  * The current field is a primary or candidate key field. 
  * The next field (taking account of Previous or Next mode) is not part of the current primary or candidate key. The next field is the field that would be next if the prompting sequence were default, that is, the field that would be next if the Next Field and <Previous Field> triggers were empty. For more information, see Next Field.
  * A modification has been made to a key field. 
  * All the key fields contain data, or any empty fields have been defined as LEN(0-0), that is, any empty fields are defined as optional. (See below for more information.) 
  * All the key fields pass the syntax checks defined for them. 
  * The Validate Key trigger completed successfully. 

---|---  
Activation: |  This trigger is activated when a primary key or candidate key field has been modified, and the user moves the cursor to a non-key field. It is _not_ activated by modifications to foreign keys or indexes (unless they form part of the primary or candidate key).  The trigger is activated in the following circumstances:

  * The current field belongs to the primary key or to a candidate key. 
  * The user moves the cursor to a field that does not belong to the primary key or to the candidate key. 
  * At least one field that makes up the primary key or candidate key has been modified. For candidate keys, this occurs only if the Validate property is selected in the Define Key form. 

The trigger is not activated if profile characters are used in one of the primary key or candidate key fields.   
  
## Description

This trigger is particularly useful when working with compound keys. The trigger is only activated when the cursor is moved out of the compound key, not when the cursor is moved from one field in the key to another. 

The Leave Modified Key trigger is one a group of triggers (Leave Field, Leave Modified Key, and Leave Modified Occurrence) that work in combination with the Validate triggers to handle all the processing that should take place when a user modifies the active path. In general, the Leave triggers are used for user interface and calculation functionality; the Validate triggers are intended to handle data validation and error trapping. 

##  Next Field

The following events always make the structure editor assume that the next field is _not_ a primary or candidate key field: 

  * The user moves the cursor with one of the following structure editor functions: 

  *     * ^ACCEPT 

    * ^STORE 

    * ^ADD_OCC 

    * ^INS_OCC 

    * ^NEXT_OCC 

    * ^PREV_OCC 

  * The user uses a cursor key to move the cursor out of the current occurrence. 

  * One of the following Proc statements is executed: 

  *     * setocc

    * store

    * $prompt to a non-key field 

## Empty Key Fields

The way that Uniface handles empty key fields and the activation of the Leave Modified Key trigger is described below. 

Consider an entity with a compound primary key. The primary key is made up of three key fields, PK1 to PK3. The user has entered values in fields PK1 and PK3, but has left the field PK2 empty. 

The activation of the Leave Modified Key trigger depends on the definition of the empty field PK2. Normally, a field in a compound key is mandatory, that is, it cannot be empty and must contain data. In this case, the Leave Modified Key trigger is not activated (see rule 5). 

However, if the empty field PK2 has been defined as LEN(0-0), the Leave Modified Key trigger is activated. This is because a definition of LEN(0-0) for a field means that it is optional, that is, it need not contain data. As such, Uniface considers the primary key to be complete and, because the user has entered data in fields PK1 and PK3 (and therefore modified them), Uniface activates the Leave Modified Key trigger. 

## Default Proc Code

The default Proc code provided by Uniface for this trigger executes the Proc statement retrieve/o to see if an occurrence already exists with this primary key either in the form or in the database. 

The default code for the Leave Modified Key trigger is shown below: 

     retrieve/o
    if ($status < 0)
    if ($status=-15) message $text(2202);Multiple hits:in foreign entity
    if ($status=-14) message $text(2205);Multiple hits:not in foreign entity
    if ($status=-11) message $text(2009);Occurrence currently locked
    if ($status=-7) message $text(2006);Duplicate key
    if ($status=-4) message $text(2003);Cannot open table or file
    if ($status=-3) message $text(2002);Exceptional I/O error
    if ($status=-2) message $text(2200);Key not found:in foreign entity
    else
    if ($status=1) message $text(2201);Key not found:foreign entity w/WRITE UP
    if ($status=2) ;One occurrence found in foreign entity
    retrieve/e
    if ($status < 0) message $text(2002);I/O error detected
    endif
    if ($status=3) message $text(2203);Occurrence un-removed
    if ($status=4) message $text(2204);Key found:occurrence repositioned
    endif
    return ($status)

This trigger makes extensive use of the $status values returned by the retrieve/o and retrieve/e statements. 

## Using $keycheck

It is possible to force this trigger to be activated using the Proc statement set $keycheck. 

## Example: Leave Modified Key

The following example runs a form that displays a list of valid foreign keys when the retrieve/o statement fails with a $status value of -2 (key not found in foreign entity). 

![Note icon](../images/note_icon.gif)Note: This type of functionality (allowing the user to look up a list of database occurrences in another form and choose one) is typical of character mode user interfaces and is not very common any more. It is more usual nowadays to populate a widget such as a drop-down list with a valrep list that contains a meaningful list of occurrences from the foreign entity. You can activate a service to generate a valrep list. 

The Proc code in the Leave Modified Key trigger of the entity in the calling form is shown below. When the retrieve/o statement returns -2 (key not found in foreign entity), the form CHOOSEONE is activated. The parameter returned by CHOOSEONE is the value of the primary key of the chosen occurrence, which is placed in the FKFIELD foreign key of the down entity in the calling form. If nothing is returned, the return -1 statement prevents the user from leaving the occurrence. 

     ; trigger: Leave Modified Key (LMK)
    retrieve/o
    if ($status < 0)
    ...[snip]
    if ($status=-2)
    message $text(2200) ;Key not found:in foreign entity
    activate "CHOOSEONE".EXEC(FKFIEKD)
    if (FKFIEKD = "")
    return -1
    endif
    endif
    else
    if ($status=1) message $text(2201);Key not found:foreign entity w/WRITE UP
    if ($status=2) ;One occurrence found in foreign entity
    ...[snip]
    endif
    return ($status)

The following Proc code would be placed in the Execute trigger of the form CHOOSEONE: 

     ; trigger: Execute (of form CHOOSEONE)
    params
      string FKEY : OUT
    endparams
    retrieve
    $CHOSENONE$ = ""
    edit
    FKEY = $CHOSENONE$

The mechanism for placing the chosen key value in the $CHOSENONE$ component variable could be built in a number of ways. For example, the user could select an occurrence by clicking on a field in the occurrence and then clicking a Select command button; the Detail trigger of the command button would contain the statement macro "^ACCEPT" and the Accept trigger would contain the following Proc code, where KEYFIELD is the name of the relevant primary key: 

     $CHOSENONE$ = KEYFIELD
    return(0)

The return(0) statement returns processing to the Execute trigger, to the line immediately following the edit statement. 

A more elegant method is to define double-click to mean ^DETAIL for the fields of the entity containing the occurrences, and place Proc in the entity-level Detail trigger as follows: 

     $CHOSENONE$ = KEYFIELD
    macro "^ACCEPT"

Provided that $status is zero, an empty Accept trigger returns processing to the Execute trigger at the line immediately following the edit statement. 

![Note icon](../images/note_icon.gif)Note:  This example is based on the default code for the trigger, which is quite general, so it can be used in both down and up entities. For any entity painted on a component, the developer knows whether or not the entity is painted as an up entity. Consequently, the developer is at liberty to remove any unnecessary Proc code for the current situation. This should not be done as part of the model definitions, but only for the entity as painted on a component. 

**Related Information**  

Validation Process Flow

[Leave Field](LeaveField.md "Trigger that defines what happens after a user successfully leaves a field \(that is, after all data validation checks have completed without error\); a negative return value prevents the user leaving the field.")

Leave Modified Occurrence

Validate Occurrence