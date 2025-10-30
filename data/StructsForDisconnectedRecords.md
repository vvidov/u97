[📋 Table of Contents](../toc.md)

---

# Using Structs for Disconnected Record Sets

Structs can be used to hold disconnected record sets, providing an alternative to the use of XML. 

When componentToStruct is used with the /reconnecttags switch, it generates a Struct that includes tags containing the occurrence metadata that is required to reconnect the data after using structToComponent. For more information, see [Occurrence Metadata](Processing_information.md "To manage the exchange of data between components and a database, metadata is maintained about occurrences, such as whether the occurrence is new or already stored in a database. This occurs transparently, so that a programmer generally does not have to handle data state.").

It is possible to update and manipulate the generated Struct, updating occurrences, adding new fields, and manually changing tags. However, when the modified Struct is loaded into the component with structToComponent, any Struct nodes that cannot be mapped to a corresponding fields, occurrences, or entities will be ignored, as will their tags. 

For more information, see [Disconnected Record Sets](Disconnected_record_sets.md "Disconnected record sets provide a way for components to maintain and share data and its state \(such as whether the data has been modified\) even when a connection to a database is not available. They are typically used for communication between web components \(server pages and web services\) and are usually implemented as XML, JSON, or Uniface Structs.").