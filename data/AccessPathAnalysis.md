[📋 Table of Contents](../toc.md)

---

# Analyzing Access Paths 

Access path analysis plays an important role in performance optimization, because access paths affect database I/O processing. Analyzing access paths is part of the process of designing an optimal data model.

A business activity gains access to its user view by activating components. A component can directly access the entities of an application model or it can access them indirectly by invoking other components. Access path analysis is a technique to establish the impact of a component on the system load by directly accessing the entities of an application model. 

The purpose of access path analysis is to: 

  * Verify whether the application model supports the user views 

  * Identify potential processing bottlenecks caused by accessing the application's database 

Access path analysis can be performed at different stages of the system life cycle. It is particularly useful during the design stage when the major decisions are taken that determine whether an application model sufficiently supports a certain user view and whether performance bottlenecks are to be expected. 

## Analyzing access paths

To perform access path analysis, follow these steps for the components you decide to prototype: 

  1. Choose the user views to analyze, based on the core business requirements and associated risks. For more information, see Identify and Prioritize User Views..

  2. Implement the data design for the selected user views in the application model. 

  3. Define frames-within-frames component designs to establish the access paths. For more information, see Frames-Within-Frames Design.

  4. Analyze the access paths based on _estimated_ data volumes to identify those that have the highest access stress rates. You can use the resulting access profile and statistics to adjust your data design before testing, or to identify the components to prototype and test first.

For more information, see [Component Entities and Paths](AccessObjectandPathDescriptions.md "The frames-within-frames diagram and the application model provide basic information about the component entities and access paths. This is information that you need to make correct estimates of the volumes and changing rates of the data in the information system.") and Access Profiles and Statistics.

  5. Create prototype components and test the data design with respect to benchmarking and providing contingencies for the risks.

  6. Refine the application model. For more information, see Refining the Application Model.

**Subtopics**

  * Identify and Prioritize User Views  
A user view comprises the data needed for a business activity. The data can come from more than one entity of the application model. Do not confuse the user view with the user interface of the application. 
  * Frames-Within-Frames Design  
Components give access to the user view of a business activity. A crucial part of the design of a Uniface component is the frames-within-frames diagram. Access path analysis requires a frames-within-frames definition for the Uniface component under consideration.
  * [Component Entities and Paths](AccessObjectandPathDescriptions.md)  
The frames-within-frames diagram and the application model provide basic information about the component entities and access paths. This is information that you need to make correct estimates of the volumes and changing rates of the data in the information system.
  * Access Profiles and Statistics  
The access profile is the sequence of all access paths needed by a user view. An access profile can be graphically represented by annotations on the entity boxes of the application model. 
  * User Views Implemented by Multiple Components  

  * Refining the Application Model  
After completing the access path analysis, you can choose to refine the application model.