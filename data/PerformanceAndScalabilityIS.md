[📋 Table of Contents](../toc.md)

---

# Performance and Scalability

The primary criterion of a usable application is that it performs its tasks (its application logic) as it was designed to do, and that it does so flawlessly. This in itself is a challenge for a software engineer. 

The most important secondary criterion is that the application should perform its tasks in an acceptable amount of time. An end-user of the application does not want to wait longer than necessary. The performance of an application is measured with respect to the time for one task to be executed by the application, that is, the time the user has to wait before proceeding.

## Overview

The documentation in this collection is intended to assist you in designing, building, and deploying Uniface applications that are optimized for performance and that can be easily scaled up to support increased loads and more users. It includes a broad mixture of information, from general guidelines to concrete coding suggestions and configuration tips.

  * Performance

  * Scalability

  * Optimization Measures

  * [Strategies for New Applications](OptimizationStrategiesForNewSystems.md "The best time to optimize performance is when you design a new application. Decisions regarding data design and access paths, choice of components, and choice of architecture, can have a significant impact on scalability and performance.")

  * [Design Considerations for Performance and Scalability](PerfOptimizingInDesign.md "The design phase provides opportunities for exploring the effect of application requirements and design decisions on performance and scalability. The data design, which lies at the heart of the Uniface application model, can affect other designs.")

    * [Data Design](DataDesignIS.md "Before defining the application model, you should model the data and relationships. You should identify which data is used most frequently and the paths that are used to access the data. This information is required to define the optimal data model. This is not necessarily the ideal data model, because it might contain redundant data to better meet performance requirements.")

    * [Analyzing Access Paths](AccessPathAnalysis.md "Access path analysis plays an important role in performance optimization, because access paths affect database I/O processing. Analyzing access paths is part of the process of designing an optimal data model.")

    * [Minimizing Access Paths](MinimizingAccessPathsIS.md "The system load caused by the access paths is expressed as access stress rates. You can shorten access paths and minimize access stress rates by storing redundant data to increase ease of access \(denormalization\) or changing the user view.")

  * [Development Considerations for Performance and Scalability](PerfOptimizingInDevelopment.md "During development, the focus of performance optimization measures is primarily on component design and Proc coding.")

    * [Performance Guidelines for Component Logic and Implementation](ComponentLogicAndImplementationIS.md "Even with an optimized application model, there are still design and implementation decisions that can affect performance, such as your choice of components, data retrieval implementation, component data structure and indexing decisions.")

    * [Component Memory Management](componentMemoryManagement.md "At runtime, component instances require memory to handle the component definition and component data. This memory is not necessarily freed when the component instance is deleted. Memory used to initially execute a component can be reused by subsequent executions of the same component, depending on the component properties Drop Component from Memory and Keep Data in Memory.")

    * Performance Contention

  * [Deployment Considerations for Performance and Scalability](PerfOptimizingInDeployment.md "There are a number of measures you can take to improve performance an scalability when configuring and deploying your application.")

    * [Load Balancing](LoadBalancingIS.md "Load balancing entails distributing the application components, databases, servers, and processing to make best use of the available resources. This can affect both where application files are located and when processing takes place.")

    * Uniface Servers

    * [Database Tuning](DatabaseTuningIS.md "The DBMS is the system layer that an application must access directly. Uniface interacts with a DBMS via a DBMS-specific connector. The DBMS contributes to the system load, so it is an area of interest for performance optimization.")

**Subtopics**

  * Performance  
The performance of an application becomes an issue if users find that the application speed (elapsed time between an end-user request and the application's response) does not meet expectations or if the application is unavailable when required. 
  * Scalability  
For coping with the more complex business applications of today and the growing number of concurrent users, adding more resources to the physical infrastructure, such as processing speed, memory, or disk space, is often done with the intention of increasing performance. However, adding hardware is not always sufficient and might not necessarily result in better performance. To efficiently use additional hardware, applications need to be scalable, that is, capable of executing pieces of the application logic on hardware specifically configured for the logic.
  * Optimization Measures  
In the past, IT organizations could address performance issues only at run time, when a performance bottleneck in either the application logic or the physical infrastructure would cause application failure. Performance monitoring and tuning tools have made the issues more manageable by providing early indicators of performance problems, but the best time to address application performance and scalability issues is when you are designing and developing the application. The measures you can implement to optimize performance depend on where you are in the application's lifecycle. 
  * [Design Considerations for Performance and Scalability](PerfOptimizingInDesign.md)  
The design phase provides opportunities for exploring the effect of application requirements and design decisions on performance and scalability. The data design, which lies at the heart of the Uniface application model, can affect other designs. 
  * [Development Considerations for Performance and Scalability](PerfOptimizingInDevelopment.md)  
During development, the focus of performance optimization measures is primarily on component design and Proc coding.
  * [Deployment Considerations for Performance and Scalability](PerfOptimizingInDeployment.md)  
There are a number of measures you can take to improve performance an scalability when configuring and deploying your application.

**Related Information**  

[Component Memory Management](componentMemoryManagement.md "At runtime, component instances require memory to handle the component definition and component data. This memory is not necessarily freed when the component instance is deleted. Memory used to initially execute a component can be reused by subsequent executions of the same component, depending on the component properties Drop Component from Memory and Keep Data in Memory.")