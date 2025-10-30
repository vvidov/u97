[📋 Table of Contents](../toc.md)

---

# Retrieve Sequential

Location for handling the processing that should occur after the structure editor function ^RETRIEVE_SEQ is activated.

Characteristic | Description  
---|---  
Trigger abbreviation| RETS  
Default Proc| udefault.xml The default Proc code provided by Uniface for this trigger contains the Proc statement retrieve.   
Default action|  If no Proc code is present in this trigger, there is no action.   
Return values| The value of $status has no effect on the structure editor.   
  
## Trigger Activation

The <Retrieve Sequential> trigger is activated by the structure editor function ^RETRIEVE_SEQ. 

## Description

This trigger is only useful in forms with behavior Record. Record behavior allows only a single occurrence of the outer entity. A retrieve statement in this trigger retrieves the next occurrence in the database with a primary key value greater than the current one; that is, the occurrence that would appear next in the sort order. 

![Note icon](../images/note_icon.gif)Note:  Uniface does not support this trigger for all DBMSs. To determine if it is supported for your DBMS, see [Data Retrieval Support](DataRetrievalSupport.md "In response to read and selectdb Proc instructions, Uniface issues connector requests to select data into a hitlist and fetch it into the calling component. Special considerations and restrictions may apply for some databases.").

If Proc code in this trigger activates the Read trigger and a negative value in the activated Read trigger is returned, I/O processing is terminated after the Read trigger completes. 

By default, the Retrieve Sequential trigger contains the following code: 

    retrieve
    if ($status <0)
    message "Retrieve sequential did not succeed; see message frame"
    endif

**Related Information**  

Retrieve