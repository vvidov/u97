[📋 Table of Contents](../toc.md)

---

# Freeing Memory

You can use memory efficiently by using appropriate component implementation techniques and configuring the application and servers appropriately. Using handles allows Uniface to help with automatic garbage collection.

## Component Implementation

For more information on the following suggestions, see [Performance Guidelines for Component Logic and Implementation](ComponentLogicAndImplementationIS.md "Even with an optimized application model, there are still design and implementation decisions that can affect performance, such as your choice of components, data retrieval implementation, component data structure and indexing decisions.").

  * Drop forms from memory as soon as they are no longer required

  * Delete instances of services that are no longer needed

  * Use limited forms with their reduced field lists

  * Clear entities as soon as the hitlist is no longer needed

  * Free cursors and locks as soon as they are no longer required

## Server Configuration

Memory problems can occur in situations where a separate server process is started for each client process, and the Uniface Router is running in shared mode. The following changes can reduce the number of server processes started and prevent running out of memory. 

  * In the client assignment file, remove the settings $SEARCH_DESCRIPTOR and $SEARCH_OBJECT. 

  * Redirect services (*.svc), udesc.urr, and uobj.dol to the client instead of the server. 

You can make server configuration more flexible by using separate assignment files, for example, database.asn for the DBMS server, sasv.asn for the application server, and env.asn for the overall environment.

**Related Information**  

$SEARCH_DESCRIPTOR

$SEARCH_OBJECT