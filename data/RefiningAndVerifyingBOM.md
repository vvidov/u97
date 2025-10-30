[📋 Table of Contents](../toc.md)

---

# Refining the Application Model

After completing the access path analysis, you can choose to refine the application model.

For example, you can:

  1. Refine the application model to reflect the business more accurately 

  2. Eliminate superfluous entities, attributes, and relationships 

If mistakes were made during the analysis phase of the application life cycle, there might be entities, relationships, or fields that are never used by users or by the system itself. Prototyping can reveal whether these fields are really needed now or for future requirements. 

  3. Denormalize, for example by adding relationships. When there is no optimal access path, it is possible to add redundant data or introduce relationships to meet the access requirements. For more information, see [Minimizing Access Paths](MinimizingAccessPathsIS.md "The system load caused by the access paths is expressed as access stress rates. You can shorten access paths and minimize access stress rates by storing redundant data to increase ease of access \(denormalization\) or changing the user view.")