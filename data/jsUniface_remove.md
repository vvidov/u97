[📋 Table of Contents](../toc.md)

---

# remove

Deletes the Occurrence.

OccurrenceObject.remove({recurse})

## Arguments

recurserecursively removes all occurrences of child entities, if there are any; optional. 

## Description

If the remove() was called on a database occurrence, the occurrence is marked for deletion. It is actually deleted only when a reconnect and then a store command is executed on the server. 

Non-database occurrences are deleted immediately on the client.

After this function is called, this Occurrence is no longer valid, so many of its functions will throw an [uniface.InvalidDataObjectException](jsUniface_InvalidDataObjectException.md "Exception thrown if the object on which the function is called is no longer valid.").

**Available On**  

[uniface.Occurrence](jsUniface_Occurrence.md "The uniface.Occurrence object provides access to selected properties of the occurrence that it represents. It is returned by the getOccurrence function of the uniface.Entity object.")

**Related Information**  

[discard](jsUniface_discard.md "Removes the Occurrence on the client.")