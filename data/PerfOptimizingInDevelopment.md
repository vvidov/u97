[📋 Table of Contents](../toc.md)

---

# Development Considerations for Performance and Scalability

During development, the focus of performance optimization measures is primarily on component design and Proc coding.

For example, aim to do the following:

  * Implement asynchronous or stateless requests whenever possible

  * Retrieve appropriate amounts of data. For example, use stepped hitlists, or create a service to return only the entity field required rather than all fields

  * Reuse retrieved data rather than requesting it each time.

  * Use correct data types to reduce conversions

  * Implement data processing at the appropriate level (entity or occurrence)

  * Use include Proc operations in preference to global Proc operations. This can improve encapsulation, which in turn assists with flexibility in deployment

**Subtopics**

  * [Performance Guidelines for Component Logic and Implementation](ComponentLogicAndImplementationIS.md)  
Even with an optimized application model, there are still design and implementation decisions that can affect performance, such as your choice of components, data retrieval implementation, component data structure and indexing decisions. 
  * Uniface Memory Use  
Uniface runs on a wide range of platforms with different memory management characteristics, so Uniface includes its own memory management system. This enables Uniface to ignore the underlying memory management details of the operating system. However, this means that it is not always possible to optimize Uniface for a specific platform. 
  * Performance Contention  
Concurrent processes might simultaneously allocate the same resources, such as certain parts of internal memory or specific rows of a table. Intensive use of the same resources by various processes cause contention and can decrease performance. In such situations, it is worthwhile to rearrange the application architecture so the required resources are allocated more selectively. An obvious way to do this is to reconsider the transaction definitions by minimizing the locking periods, the amount of locked data, or both.

**Related Information**  

[Component Memory Management](componentMemoryManagement.md "At runtime, component instances require memory to handle the component definition and component data. This memory is not necessarily freed when the component instance is deleted. Memory used to initially execute a component can be reused by subsequent executions of the same component, depending on the component properties Drop Component from Memory and Keep Data in Memory.")