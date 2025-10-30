[📋 Table of Contents](../toc.md)

---

# Combining Separate Entities

Another way to improve performance is to combine several entities into a single entity. 

For example, the original model has separate entities for ORDERLINE, COVERED_ITEM, DELIVERYLINE, and PART. You can combine these into a single entity called ASSEMBLY as shown in the following illustration: 

Figure 1. Access Profile for Redefined Entity  
![Access profile for redefined entity](../images/AccessProfileRedefinedEntity.jpg)

The access profile and the frames-within-frames diagram for this situation is shown in the following illustration: 

Figure 2. Access Profile and Frame-Within-Frames Using Redefined Entity  
![Access profile and frame-within-frames using redefined entity](../images/AccessProfileFWFRedefinedEntity.jpg)

The amended access profile is shown in the following table. 

Table 1. Access Profile Statistics for Redefined EntityAccess profile | Via | Selected Occurrences (avg.) | Access Stress Value  
---|---|---|---  
>Configuration  | configuration_id |  1  | 1  
Configuration>>Assembly  | configuration_id |  5  | 5  
Assembly>Material  | material_id | 1 | 5  
_Total Access Stress Rating_ | 11