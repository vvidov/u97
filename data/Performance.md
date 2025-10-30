[📋 Table of Contents](../toc.md)

---

# Performance

The performance of an application becomes an issue if users find that the application speed (elapsed time between an end-user request and the application's response) does not meet expectations or if the application is unavailable when required. 

Performance depends on such factors as: 

  * Available computing resources 

  * System load 

  * System efficiency 

  * Concurrency 

  * Transaction complexity

  * Rush hour processing

In practice, there might be only a limited budget for optimizing performance, so it makes sense to first address those issues with the highest impact on performance. 

## Performance Optimization Checklist

The following checklist presents the areas of interest based on their impact on performance. The order is not absolute and you might want to reconsider it for your particular circumstances. For example, database indexes and layout of entities are related to data design, so you might consider them together. However, as a general rule, it is recommended that you examine the issues in the following order:

  1. Expectations regarding response times 

  2. Available computing resources 

  3. System load balancingSee [Load Balancing](LoadBalancingIS.md "Load balancing entails distributing the application components, databases, servers, and processing to make best use of the available resources. This can affect both where application files are located and when processing takes place.")

  4. Data designSee [Data Design](DataDesignIS.md "Before defining the application model, you should model the data and relationships. You should identify which data is used most frequently and the paths that are used to access the data. This information is required to define the optimal data model. This is not necessarily the ideal data model, because it might contain redundant data to better meet performance requirements.")

  5. Process contentionSee Performance Contention

  6. Component logicSee [Performance Guidelines for Component Logic and Implementation](ComponentLogicAndImplementationIS.md "Even with an optimized application model, there are still design and implementation decisions that can affect performance, such as your choice of components, data retrieval implementation, component data structure and indexing decisions.")

  7. Component implementationSee _Component logic_

  8. Database indexes 

  9. Choice of componentsSee [Component Implementations and Performance](ComponentImplementations.md "Your choice of implementation technology and the way in which the component is implemented can affect performance.")

  10. Swapping 

  11. Web servers

  12. DBMS tuningSee [Database Tuning](DatabaseTuningIS.md "The DBMS is the system layer that an application must access directly. Uniface interacts with a DBMS via a DBMS-specific connector. The DBMS contributes to the system load, so it is an area of interest for performance optimization.")

  13. Operating system and the network 

  14. Layout of entitiesSee [Layout of Entities and Fields](EntityLaoyoutIS.md "The choices you make in ordering and indexing entity fields can have a negative impact on performance.")