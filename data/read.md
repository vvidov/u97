[📋 Table of Contents](../toc.md)

---

# Read

Trigger for handling the processing that should fetch an occurrence from the database.

Characteristic |  Description  
---|---  
Trigger abbreviation|  READ  
Default Proc|  udefault.xml The default Proc code contains the read Proc statement.   
Default action|  None  
Return values|  If $status is less than zero, database I/O is terminated. No further Read triggers are activated for the current I/O request.   
  
## Trigger Activation

The Read trigger is activated whenever an occurrence must be fetched from the database for the first time. It is activated by the retrieve statement, or any action or event where data is required (for example, setocc to an occurrence that has not been displayed yet). This trigger is not directly activated by any structure editor function. 

The trigger is also activated by printing. 

Outer entities have their Read triggers activated first because key transport must take place before the inner entities can be retrieved. 

## Description

By default, the Read trigger contains a single read statement. In this case, at run time Uniface carries out the read action without invoking the Proc interpreter (unless the debugger is active). This feature improves performance. 

You can implement paranoid locking by adding the /lock option to the read statement. This locks the occurrence when it is first read from the database, eliminating the extra read statement implicit in the lock statement in the [Lock](Lock.md "The Lock trigger is the location for the lock statement and associated logic. It is activated for cautious and optimistic locking when modifying or writing a database occurrence.") trigger. 

You are advised not to place a retrieve or forentity statement in the Read trigger. Although the retrieve statement can be placed in any trigger, but is conventionally placed in the Retrieve trigger. 

You can place assignments after the read statement. This is often a good place to initialize non-database fields. However, be careful with assignments places _before_ the read statement. If an assignment sets the value of a field that belonging to the Read triggers parent entity or to a child component entity, the assigned value is overwritten when the read statement is executed. 

You can restrict user access to a subset of the data available by including a where or u_where clause in the read statement. (A where clause is database-specific; a u_where clause is database-independent.) Not all databases can handle these clauses; in this situation Uniface itself handles the clause. These clauses are used in addition to those specified by the user in the retrieve profile entered before the ^RETRIEVE function is activated. For example, the following Proc code in the Read trigger only allows the user to ^RETRIEVE occurrences where the SALARY field is less than 25000: 

     trigger _Read
    read u_where (SALARY < 25000)
    end; end _read

## Read Trigger Processing

The Read trigger is usually activated when the user tries to ^RETRIEVE data, but it is also activated when the structure editor needs to get entity occurrences that are not yet present into the component. Uniface does not retrieve all the occurrences into the component for reasons of memory, performance, transaction control, and so on. 

The user or application can at that point address occurrences if required, without having to start the whole database I/O transaction again. Only the occurrences that have been addressed at that time are present in the component. This usually means only those that can be seen on the screen or that have been handled in some way by a Proc statement. 

When an occurrence becomes visible or gets focus by being handled by a Proc statement (for the first time since retrieving it), the structure editor activates the Read trigger as many times as necessary to get that occurrence into the component. This means that Proc statements, such as setocc and print, and structure editor functions, such as ^NEXT_OCC, can cause the structure editor to activate the Read trigger totally outside the end user's influence.