[📋 Table of Contents](../toc.md)

---

# retrieve/reconnect

Reconnect data loaded from a disconnected records set (XML, JSON, or Struct) with the occurrences in a database or component. 

retrieve/reconnect {EntityName} 

## Parameters

EntityNameentity painted on the component. Can be a string, or a field, variable, function, or parameter that evaluates to a string. 

## Return Values

Table 1. Values returned in $status Value |  Meaning  
---|---  
0 |  Occurrence was successfully reconnected.   
>0 |  Number of errors encountered.  In this context, an error is defined as the number of times an On Error trigger returned a negative value.   
  
## Use

Allowed in all Uniface component types.

## Description

Used after the xmlload, webload, structToComponent statements, retrieve/reconnect resolves the occurrence state information stored in the processing information attributes of the XML stream. The procedure followed for each occurrence depends on the value of the status attribute, described in the following paragraphs, for each occurrence in the XML stream. For more information, see [Occurrence Metadata](Processing_information.md "To manage the exchange of data between components and a database, metadata is maintained about occurrences, such as whether the occurrence is new or already stored in a database. This occurs transparently, so that a programmer generally does not have to handle data state.") and [Reconnect Process](Reconnect_process.md "The reconnect process merges data in disconnected occurrences with data in the component, and resolves the state information that is stored in the modification status attributes. It removes duplicates of occurrences, removes occurrences marked for deletion from the component, and sets the appropriate modification flags.").

The behavior of retrieve/reconnect is the same as reconnect. For more information, see [reconnect](reconnect.md "Reconnect data loaded from a disconnected record set \(XML, JSON, or Struct\) with the occurrences in a database or component.").

## Example: Receiving an XML Stream

The following code shows an operation that receives an XML stream, and loads the data from the XML into the components data structure. 

    operation XMLIN
    ; This operation receives and
    ; reconnects an XML stream.
    
    params
       xmlstream [DTD:ABCDTD.ABC] MYSTREAM : IN
    endparams
    
    clear
    xmlload MYSTREAM, "DTD:ABCDTD.ABC"
    retrieve/reconnect
    ...

**Proc**  

xmlload

webload

structToComponent

[$occvalidation](occvalidation.md "Identify whether an occurrence requires validation.")

[$instancemod](instancemod.md "Return the modification status of data in the current component instance.")

[$formmod](formmod.md "Return the modification status of data in the current form.")

[$fieldvalidation](fieldvalidation.md "Identify whether a field requires validation.")

[fieldsyntax](fieldsyntax_1.md "Set the syntax attributes of the specified field.")

[$fieldsyntax](fieldsyntax.md "Set or return the syntax attributes of the specified field.")

**Related Information**  

[Disconnected Record Sets](Disconnected_record_sets.md "Disconnected record sets provide a way for components to maintain and share data and its state \(such as whether the data has been modified\) even when a connection to a database is not available. They are typically used for communication between web components \(server pages and web services\) and are usually implemented as XML, JSON, or Uniface Structs.")