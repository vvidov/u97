[📋 Table of Contents](../toc.md)

---

# Minimizing Access Paths

The system load caused by the access paths is expressed as access stress rates. You can shorten access paths and minimize access stress rates by storing redundant data to increase ease of access (denormalization) or changing the user view. 

Denormalization has a major impact on the application model and therefore on the application. Denormalization is usually considered before changing the user-view, because the latter affects the information processing capabilities offered to the end-users. 

Denormalization measures include the following: 

  * Adding redundant relationships between entities of the Uniface application model 

  * Combining separate entities into a single entity 

  * Splitting an entity horizontally by dividing different sets of rows in separate entities 

  * Splitting an entity vertically by dividing different sets of columns in separate entities

  * Replicating entities

  * Temporarily isolating rows in a separate entityisolating a set of related rows of different entities into a single entity for intensive processing 

  * Adding redundant attributes, for example, for storing processing results or storing state information 

Although it is an effective way to improve performance, denormalization should be applied carefully because it makes the application harder to maintain. Also, a denormalized application model no longer reflects the business correctly. 

The listed denormalization measures are modifications to the data model. Several products implement denormalization on a more technical level, leaving the data model as it is. For example, some databases support table replication, and data warehousing products temporarily isolate data.

**Subtopics**

  * [Adding Redundant Relationships](AddingRedundantRelationships.md)  
One possibility to improve the performance of the user view is to add a new relationship. Adding a new relationship can shorten an access path, but it might require extra I/O to keep the database consistent.
  * [Combining Separate Entities](CombiningSeparateEntities.md)  
Another way to improve performance is to combine several entities into a single entity. 
  * [Denormalizing a Multitype Relationship](DenormalizingMultitypeRelationship.md)  
A multi-type relationship can be used to combine separate entities when the subentities contain no or very few attributes. In this case, the super entity and its subentities could be redefined as one Uniface entity that has a type code indicating the role of each occurrence in this redefined entity. Uniface subtypes can then be used to handle the subset of occurrences. 
  * Splitting an Entity Horizontally  
Defining separate entities for subsets of rows that are part of the same entity can boost performance under certain conditions.
  * Splitting an Entity Vertically  
Defining separate entities for subsets of columns that are part of the same entity can boost performance in some cases .
  * Replicating Entities  
To improve performance if there is no single location that can be easily accessed by all relevant processes, it might be necessary to define the same entity more than once. 
  * Temporarily Isolating Rows in a Separate Entity  
Temporarily storing related data from several entities into a single entity for subsequent processing can result in a significant performance improvement.
  * [Adding Redundant Attributes](AddingRedundantAttributes.md)  
In some situations, introducing an extra attribute helps to improve the performance. The attribute is used to store processing results.